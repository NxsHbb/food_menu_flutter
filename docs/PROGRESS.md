# Progress

Newest first. One entry per completed task.

## Fix — the release APK, which had not built since the toolchain moved

Branch `fix/release-lint-jdk`, PR TBD. **App only, one Gradle file.**
Clears the blocker recorded against **task 13.2**; 13.2 itself stays open.

`flutter build apk --release` died in `lintVitalAnalyzeRelease` with
`NoSuchMethodError: List.removeLast()`, blamed on `url_launcher_android` and
`webview_flutter_android`. Neither plugin was at fault and neither was AGP.

**The JDK was pinned outside the repo.** `~/.gradle/gradle.properties` set
`org.gradle.java.home` to temurin-17, machine-wide. AGP 9.3.1 ships a lint
whose classes are Java 17 bytecode calling a **Java 21** method, so it loads
and then dies when the call is reached. Proved by running the same task on the
same code with only the daemon JVM changed: fails on 17, passes on 21.

### Why the fix is where it is
A project `gradle.properties` cannot win — Gradle reads the one in
`GRADLE_USER_HOME` first. Daemon JVM criteria does win:
`android/gradle/gradle-daemon-jvm.properties` with `toolchainVersion=21`,
verified from a cold start with every daemon stopped. Gradle then downloaded
Adoptium 21.0.7 into `~/.gradle/jdks/` rather than using Android Studio's JBR,
which its detection does not look inside — so a fresh clone and CI fix
themselves and pay one download.

**Habib's `~/.gradle/gradle.properties` is untouched.** It is machine-wide and
affects his other projects, so the repo now selects its own JDK instead of
asking him to change it.

### Verified on the handset, not just in Gradle
`app-release.apk` (57.4MB) built, installed on the OnePlus and launched: the
shell draws, the brand colour is applied, no `FATAL` in logcat. The menu sits
on a spinner because the baked-in default base URL is `192.168.0.171:8080`,
the Mac is now on `192.168.0.145`, and the dev site is not running — unrelated
to this fix, and a release APK for real use is built with
`--dart-define=FOOD_MENU_BASE_URL=...` anyway.

**Still signed with the debug key.** `android/app/build.gradle.kts` carries
Flutter's default TODO, so this proves the build, not the signing. Signing is
13.2's remaining work.

### Gates
`flutter analyze` clean, `flutter test` **1177 pass** — on top of
`fix/token-fixture-expiry`, without which four auth tests fail for reasons
that have nothing to do with this branch.

## Fix — four auth tests that started failing on their own

Branch `fix/token-fixture-expiry`, PR TBD. **App only, test code only.**

Found while running the gates for the Phase 13 lint work, not reported: the
suite was **1173 passing, 4 failing** against a tree identical to `main`.

`sessionFor()`, the shared signed-in-session fixture, pinned its clock to
`DateTime(2026, 11, 5, 12)` and gave the refresh token 30 days. That expiry
was **2026-12-05 12:00**, so from 2026-12-06 the fixture handed every test a
session whose refresh token was already dead. Four tests in
`token_persistence_test.dart` failed — a rotated pair never persisted, four
concurrent refreshes all answering false, a blipped refresh clearing the
session, a second refresh making no request. All four are the same fact: the
controller refused to spend a spent token, which is the behaviour those tests
exist to protect everywhere else.

The fixture is on `DateTime.now()` now. `expiredRefresh()` is unchanged — it
already built its expired pair relative to the clock, which is why it was the
one refresh test that kept passing. `FINDINGS.md` has the rule that falls out
of it.

### Gates
`flutter analyze` clean, `flutter test` **1177 pass** — the same 1177 task
16.1 recorded, so nothing was skipped or deleted to get there.

## Task 16.1 — no store could switch push on

Branch `mobile-app` in `tlp-food-menu`, PR TBD. **Free plugin only.**

Pro #44 registered `fmp_enable_push` and `fmp_push_service_account` and
nothing rendered them, so the setting existed and could not be set. There is
now a **Mobile App Push** section under Communication, beside SMS & WhatsApp:
the switch, and the service-account textarea behind it.

### The save was eating the private key, which is the real content of this task
`new_settings_response()` unslashed every value twice, which strips the
backslash from each `\n` in the pasted JSON. The JSON still parsed and Pro
still answered `enabled() === true`, so the store would have looked configured
and sent nothing — `openssl_sign()` cannot use a key without line breaks.
`Fns::sanitize_json_setting()` and `Fns::json_setting_keys()` carve out the
JSON settings; `FINDINGS.md` has the detail and the one-line shape of the bug.

### What the screen checks for you
The textarea parses what is pasted and says what it is: the Firebase project
and service-account email when it is right, and otherwise which of
`project_id`, `client_email`, `private_key` is missing, or that the JSON is
truncated. It also catches a `private_key` with **no line breaks**, which is
exactly what an option saved before the fix contains — so a store that pasted
a key last week is told why it never worked instead of being left guessing.

### Gates
`flutter analyze` clean, `flutter test` 1177 pass — no Dart changed, both run
because the rule says so. PHP `-l` clean on both edited files, and all four
changed JS files parse.

### Verified against the real handler, not a simulation
A real 2048-bit RSA key was built into a service account shaped exactly as
Firebase hands it over, posted through `new_settings_response()` with a
slashed `$_REQUEST` the way WordPress delivers one, and read back out of the
option: byte-identical to the file, 28 lines intact, `openssl_sign()` produces
a 256-byte signature, and Pro's own `AppPushSender::service_account()` accepts
it and `enabled()` answers true. The dev site's settings option was backed up
first and restored to the byte afterwards.

**Source only, so the section is not in wp-admin yet.** The bundle is not
rebuilt here — no lockfile, and a build from pristine source rewrites 13 asset
files — so the section appears once `assets/js/admin-settings.min.js` is built
by the release toolchain, and not before. Its markup has therefore not been
seen rendered either: the JSX parses and follows the WhatsApp section it sits
beside, and the layout wants an eyeball after that build.

## Task 15.3 — the checkout's optional sections ran into each other

Branch `fix/checkout-spacing`, PR TBD. App only.

### The rule, which is the whole fix
**A gap belongs to the section that may not be there.** `ShippingSection`
leaves without a card on three paths and `TipSection` on two, so a `SizedBox`
in the screen's list outlives the thing it was spacing: a pickup order with
tips off would have shown two gaps in an empty stretch of screen. Each now
carries its own `Padding(bottom: space12)`, the way `CheckoutFieldsSection`
already did. `PaymentSection` always draws, so it needs none and ends the run.

### Two more offenders, found by measuring rather than reading
The test measures the **drawn cards** — every `CheckoutCard` on the screen,
sorted top to bottom, and the distance from each to the next. That turned up
two gaps of zero that the report had not mentioned and that reading the list
would not have shown:

- **Below the contact details.** The gap there was being left to
  `CheckoutFieldsSection`'s own padding — which vanishes with the section, and
  that section draws nothing at all on a store with no extra questions. Which
  is most of them, so the two cards were flush on almost every store.
- **Below the sign-in card.** Only drawn on the signed-out branch, which no
  screenshot in the earlier passes had been taken on.

Both are always drawn where they appear, so their gaps sit in the list rather
than inside them — the rule above applies to sections that can vanish, not to
every section.

### The cart screen had the same bug and is fixed with it
`TipSection` is on the cart too, where it sat between two `SizedBox`es. With
the gap now inside it, the trailing one would have doubled the spacing — and
it had already been stray in its own right, leaving 24dp between the lines and
the totals on any store with tipping off.

### Gates
`flutter analyze` clean. `flutter test` — 1177 pass, 5 new.

### Verified on the handset
OnePlus 8T against the live store, signed out: the sign-in card, the tip and
the payment list evenly spaced, with the delivery method absent — which is one
of the vanishing sections, drawing nothing and leaving nothing behind.

## Task 15.2 — a dish had one photo, no slider and no viewer

Branch `feat/dish-gallery`, PR TBD. App **and** content, as the plan had it.

### The app half
`DishGallery` replaces the hero's single `Image.network`: a `PageView` across
every photo with dots over the picture, and a full-screen viewer on tap —
pinch to zoom, double tap to toggle, swipe between, close. **No payload work
was needed.** `Product.images` has carried the whole list all along and
`primaryImage` is just `images.first`; the hero drew that one and dropped the
rest.

Two things turned up that the plan could not have known:

- **The scrim ate the taps.** The hero's gradient covers the whole box, and
  nothing underneath had ever been tappable, so nobody noticed it takes every
  pointer. It is an `IgnorePointer` now.
- **`InteractiveViewer` cannot live inside a `PageView`.** Its scale
  recognizer claims the pointer the moment one moves, so the photos stopped
  paging entirely; `panEnabled: false` does not help, because the recognizer
  still wins the arena and then does nothing with what it won. The viewer's
  gestures are written out instead — a pinch recognizer that ignores a single
  finger, a pan registered only while zoomed, and a double tap. Written up in
  `FINDINGS.md`.

### The content half
Seeded on both stores, **idempotent**, and the live one is scripted in
`tool/seed/seed_live_galleries.py` so it can be re-run or reviewed.

| | Before | After |
|---|---|---|
| Local | 28 dishes, every one a single photo | 9 dishes carry 2–3 extra, from their own category |
| Live | 16 dishes sharing **6** photos; 3 with none at all | 25 dish photos uploaded; all 16 carry 3–4, none without |

**This overrode a decision in the plan, with Habib's say-so.** Phase 15 said
galleries would reuse media already on each site so nothing new landed on a
public demo. The live library turned out to hold six photos for sixteen
dishes and nothing at all for drinks or desserts, so "reuse" would have meant
Margherita showing a steak. Uploads were probed first — they work, and so do
media deletes, so it is reversible.

### Verified on the handset
Both stores, on the **OnePlus 8T**: the dots, the swipe, the viewer opening on
the photo that was tapped, paging inside the viewer, and double-tap zoom.
A two-finger pinch cannot be synthesised through `adb`; it is covered by a
widget test driving two pointers, and is the one gesture no terminal checked.

### Gates
`flutter analyze` clean. `flutter test` — 1172 pass, 13 of them new.

## Task 15.1 — a placed order left the cart full

Branch `fix/cart-empty-docs`, PR TBD. **The fix is in Pro** (`radiustheme/food-menu-pro` #46,
branch `mobile-app`); the app changed two comments and nothing else. It already
re-read the cart after a successful order and only ever believed what the
server told it.

### What was measured
One order per gateway class, on the **live** store and again on the **local**
one. The local run went twice against the same build — with `X-FMP-App` and
without — so the header is the only difference between the columns:

| Gateway | Class | No header | With header |
|---|---|---|---|
| `cod`, `bacs`, `cheque` | offline, the app finishes it | emptied | emptied |
| `razorpay` | redirect | **kept** | emptied |
| `ppcp-gateway` | redirect | **kept** | emptied |
| `paypal` (PayPal Standard) | redirect | **kept** | emptied |
| `stripe`, `stripe_klarna`, `stripe_cashapp` | pay page | refused — no deferral without the header | emptied |
| `woocommerce_payments` | pay page | **kept** | emptied |

The "no header" column is the **website's** own behaviour, unchanged by the
fix. PayPal Standard was the plan's second suspect and is confirmed: it is not
enabled on the live demo, so it was measured locally, where the legacy gateway
was enabled for the run and switched off again afterwards.

### Paying does not rescue it
The question the plan could not answer from an unpaid order. Live store,
**order #100**, WooPayments test mode, card 4242, driven on the **OnePlus 8T**
through the real UI: the order was placed, paid on the store's pay page, and
the app said *"the kitchen has your order and is getting started"* — task
12.1's wording for a genuinely paid order. The cart still held the dish
afterwards. So the hole is in order *placement*, not in payment completion,
and a customer who pays is left with the thing they bought still in the cart.

### A refusal keeps the cart, and that was measured too
The fix empties on `success` and `pending` only. Proving the other branch
needed a payment that fails, which no gateway here does on demand, so a
throwaway mu-plugin forced `PaymentResult` to `failure` behind a magic header
on the local site. Checkout returned 400 and the cart still held its line.
The mu-plugin was deleted immediately afterwards.

### Gates
`flutter analyze` clean. `flutter test` — 1159 pass.

### What it cost
Three live orders' worth of residue in the test customer's cart before the
pattern was obvious — see `FINDINGS.md`, the cart that is not the app's cart.

## The first iPhone pass, against the live site

Branch `docs/ios-device-pass`, PR TBD. **No Dart changed.** The diff is docs
plus Flutter 3.50's own iOS project migration.

### What was verified
Release build, `com.foodmenu` 1.0.0, on the cabled **iPhone 11 (iOS 18.7.2)**,
pointed at `https://radiustheme.net/demos/food-menu`. Five checks, chosen
because they exercise platform code the OnePlus passes structurally could not:

| # | Check | Result |
|---|---|---|
| 1 | Menu loads — banners, dishes, real dollar prices | pass |
| 2 | Dish detail and add-on selection | pass |
| 3 | Sign in, force-quit, reopen still signed in | pass |
| 4 | Add to cart, checkout screen | pass |
| 5 | Card payment opens the store's pay page in the webview | pass |

Checks 3 and 5 are the ones worth the trip. **3** puts
`flutter_secure_storage` on the real iOS **Keychain**, which is
entitlement-gated on a device and which nothing in the 1159 tests or any
Android run touches. **5** is `webview_flutter_wkwebview` on **WKWebView**, a
different engine from Android's, carrying task 12.3's pay page and task 12.6's
gateway preselect.

Habib drove the handset; there is no CLI screenshot or input API for a
physical iPhone.

### Gates
`flutter analyze` clean. `flutter test` — 1159 pass.

### What it cost to get there
Four failed launches, each reporting something other than its cause. Written
up in `FINDINGS.md` as four sections; the short version:

- A **locked** iPhone fails the build with `No Xcode build settings have been
  found`, which mentions neither locking nor the developer disk image that is
  actually refusing to mount.
- A **release build over a profile build** is refused as
  `ApplicationVerificationFailed`, which reads as a certificate problem and is
  a broken bundle seal. `flutter clean` fixes it. This one has teeth for 13.2.
- `flutter run` on an iOS device needs **Xcode's AppleScript automation and
  Xcode closed**, so iOS device runs are not scriptable the way `adb` is.
- A **profile build launched from the home screen draws a white screen** while
  the same binary renders correctly under `flutter run`. Cause not
  established; recorded as an observation. Release is the build to verify with.

### The iOS floor moved, and that is a product fact
Flutter 3.50 migrated the iOS project on first invocation: minimum deployment
target **13.0 → 15.0** in `Podfile` and `project.pbxproj`, and Swift Package
Manager integration added to the project and scheme. Not optional — 3.50
dropped iOS 13 and 14 — but it means **the app's floor is now iOS 15.0**,
which belongs on the store listing and not only in a build file. Carried here
rather than swept into an unrelated commit.

### Confirmed, not predicted
`privacy_policy_url` is **empty** on the live demo site. This was an open
dependency written as "check before 13.2"; it is now measured and it is empty,
so a submission from that store would fail. WordPress ships the page as a
draft and nobody published it.

## Task 12.6 — the pay page chose the gateway, not the customer

Branch `fix/pay-page-gateway-preselect`, PR TBD. **Pro only** — no Dart
changed; this repo's diff is docs.

### What it looked like
A Klarna order, opened on the store's pay page by task 12.3. The summary at
the top of the page said **Payment method: Klarna**. The radio twelve lines
below it was **Cash on delivery**, checked, with its description box the only
one not `display:none`. Reproduced the same way on Stripe card and Cash App.

Tapping *Pay for order* from there does not pay by card. `pay_action()` reads
`$_POST['payment_method']` and calls `$order->set_payment_method()` on it, so
the order becomes a cash-on-delivery order and no money is taken at all — and
the only sign is a radio nobody looked at, on a page the customer did not
expect to have to read.

### The cause
`order_pay()` calls `WC_Payment_Gateways::set_current_gateway()`, which
prefers the session's `chosen_payment_method` and falls back to
`current( $gateways )` — the first available gateway. The app's customer
arrives in a fresh webview with no WooCommerce session, so the fallback is the
only branch that ever runs for us. Task 12.3 inherited it whole.

### The fix
`AppWebCheckout::preselect_chosen_gateway()` on `before_woocommerce_pay_form`
— the one hook that fires after `set_current_gateway()` and before
`form-pay.php`, and the one handed the gateway list. It clears `chosen` on
every gateway, then sets it on the order's own. Clearing first is not
decoration: WooCommerce's gateways are singletons for the request, so without
it two radios end up checked.

Gated on the `_fmp_app_web_checkout` meta, like the rest of 12.3's changes, so
the website's own pay page keeps WooCommerce's behaviour.

A gateway the store switched off between placing and paying preselects
**nothing** and prints a notice naming it. An unpaid order is recoverable; one
silently paid by the wrong method is not.

The gateway list is still rendered in full. A customer whose card is refused
needs another way to pay, and the defect was that the mis-pick was silent —
not that a deliberate change is possible.

### Proved twice
**On the dev store, by HTML.** The same order, before and after:

```
before:  value="cod"            checked='checked'    box visible
         value="stripe_klarna"                       display:none
after:   value="cod"                                 display:none
         value="stripe_klarna"  checked='checked'    box visible
```

Every available gateway was then driven through the hook against the store's
real gateway objects: five preselected correctly, exactly one chosen each
time, and two switched-off ids left nothing chosen and printed the notice.

**On the OnePlus, end to end.** A Klarna order placed through the app, order
**#172**. The webview opened under the app's own Klarna header, Klarna's radio
was selected, cash on delivery and card were not, and Klarna's panel was open
with its real terms — *4 interest-free payments of $41.80*. Task 12.5's fix
showed itself on the way past, scrolling the empty `Apartment / buzzer` field
back into view.

### Left behind
Order #172, pending and unpaid, on `customer@foodmenu.test`.

## Task 12.5 — the button that looked dead

Branch `fix/checkout-validation-reveal`, PR TBD. App only.

### What it looked like
Tapping **Place order** did nothing. No spinner, no snackbar, no movement —
and no order. It survived a relaunch, three gateways and a fresh cart, which
is exactly how a dead button behaves. The cause was two screens up: the dev
store's required `Apartment / buzzer` field (task 8.2) was empty, the form
refused, and the only sign of it was a red message nobody could see.

The validation was never wrong. `_placeOrder()` marked the field and returned,
on the reasonable-sounding assumption written in its own comment — *"Everything
it checks is on screen"*. That holds for the name and the phone, which the app
puts near the top. It stops holding the moment a **store** adds its own
questions, because they land above the payment section while the button that
validates them is pinned to the bottom.

### The fix
The first failing field is scrolled into view. `FormState` keeps its fields
private, so there is nothing to ask for the one that failed; the tree under
the form is walked instead for the first `FormFieldState` with `hasError`.
Inside a `ListView` the tree order **is** the visual order, so the first hit is
the topmost failure rather than an arbitrary one.

The fallback is not decoration. A field scrolled well out of the viewport can
be recycled, and `_inViewport` in the test proves that happens at handset
height. When nothing errored is still mounted there is no context to scroll to,
so a snackbar says it instead — silence is the defect, not an acceptable
outcome of it.

### Proved by a test that fails without it
`the question that blocks the order is scrolled back into view` pumps the
checkout at **390x700** rather than the harness's default 390x2400 — the tall
surface exists so other tests never scroll, and it is precisely what hid this.
The phone is filled first so the store's own question is the only thing
failing, otherwise the test could pass by scrolling to somebody else's error.
Commenting out the one new call turns it red.

### Left alone
The inline message, the `autovalidateMode` flip and the readiness check below
it are untouched. This adds the one thing missing: telling the customer where
to look.

## Task 12.3 — the card gateways, and four walls behind them
Branch `feat/card-via-pay-page` (Pro only), PR TBD. **No app code at all** —
12.2 and 12.4 had already built everything the app needed.

### The cheap route, chosen over the native SDK
A gateway that collects a card expects its own JavaScript to have run before
the order is posted. Stripe's Store API path refuses outright — *"The selected
payment method type is invalid"* — and the failure comes **before an order
exists**, so the app could not place a card order at all.

The planned fix was `flutter_stripe` plus a PaymentIntent brokered in Pro:
one gateway fixed, a native dependency on both platforms. The route taken
instead hands the gateway to WooCommerce's own `order-pay` page, which fixes
**every** card gateway at once and adds nothing. `StoreApi\Legacy` skips the
gateway whenever a result already carries a status, so setting one at priority
5 means nothing is charged and the order is left pending.

### Four walls, none of which a test would have found
Each was invisible until a real browser loaded a real order, and each looked
like the previous one's symptom:

1. **The store's Checkout page is the Checkout block.** It renders payment in
   JavaScript from `wc/store/v1/order/{id}`, which **401s a guest** carrying
   only the order key. An app customer is a guest to the website however
   signed in they are to the app. The block mounted, could not read the order,
   and drew nothing — in the webview *and* in Chrome, which is what proved it
   was never a webview problem.
2. **`get_checkout_payment_url( true )` omits `pay_for_order`.** Without it
   `WC_Shortcode_Checkout::order_pay()` renders the **receipt** view — an order
   summary and nothing to pay with. Razorpay never noticed: its own receipt
   hook draws its modal either way.
3. **Email verification.** WooCommerce asks a guest to verify the order's
   email outside a ten-minute grace period, so a customer returning to an
   unpaid order got an email field instead of a card field.
4. **A login wall.** `order_pay()` refuses unless the viewer
   `can( 'pay_for_order' )` or is logged in — and WooCommerce grants that
   capability to anyone holding a **guest** order's key. An app order belongs
   to a real customer, so it failed the test that a guest order passes.

### What that last one is, precisely
The fix extends WooCommerce's own rule rather than inventing one: **possession
of the order key is the proof**, as it is for guest orders and for the "pay
for this order" links WooCommerce emails. The capability is granted for that
one order, only when the key in the URL matches, and only for orders the app
deferred. Worth knowing it is a deliberate widening and not an oversight.

### Everything is gated on one piece of meta
`_fmp_app_web_checkout`, written when the checkout defers. The website's own
checkout, pay page, verification and login are untouched — the standing rule
that plugin work for the app must not change the website, kept through four
changes that all live on shared filters.

### Found by reproducing locally, after guessing wrongly twice
Two theories died on the way: that an empty cart killed gateway availability
(it does not — `stripe is_available=true` with an empty cart), and that the
webview was at fault. Both were settled in minutes on the local site with a
throwaway logging plugin, after much longer spent inferring from curl against
production. The local site is where this should have gone sooner.

### Verified on the device
Order #81 placed with Credit / Debit Card: the pay page renders **inside the
app** with the order table, every enabled gateway, and Stripe's own card
fields — *"Test mode: use card 4242 4242 4242 4242"*. No login form, no
verification form.

## Fix — PayPal's cancel link left the customer on the shop's website
Branch `fix/payment-return-detection`, PR TBD. **App only.** 1158 tests, six
new.

### Found on the first device run with PayPal
"Cancel and return to Food Menu" does not go to `order-received` and carries
no `cancel_order`. It lands on the shop's **cart page** — so task 12.4's
classifier said "allow", the webview rendered the shop's own website inside
the app, and the customer sat on "Your cart is currently empty!" under a
header still reading **PayPal**, with nothing to press.

Every unit test passed throughout. Nothing short of a real gateway would have
produced that URL.

### Enumerating landing pages was the wrong shape
12.4 matched two patterns, both WooCommerce's: `order-received` and
`cancel_order`. But a gateway returns wherever the **store** told it to, and
PayPal, Razorpay and the next one will each pick differently.

The rule is now the store's own **host**: back on it, on anything that is not
the `order-pay` page the payment started from, means the payment is over —
paid, cancelled or abandoned — and the order says which. The two old patterns
stay as a backstop for a store whose host the app could not parse.

`www.` is folded, because a shop served from `example.com` that redirects
through `www.example.com` is not a different shop.

### And a claim of mine was wrong
12.2 argued for a Custom Tab partly because "PayPal refuses to sign anybody in
inside an embedded webview". **It does not** — its sandbox login rendered and
accepted input in the webview on this device. Corrected in `PLAN.md` and
`FINDINGS.md` rather than quietly left. The dependency argument for the Custom
Tab stood on its own; this one never should have been made.

### Verified
PayPal order **#68** placed, login page drawn inside the app, Cancel tapped —
the screen closed itself and returned to **Finish your payment**, naming
PayPal. Which is what it should have done the first time.

## Task 12.4 — the gateway, inside the app
Branch `feat/in-app-payment`, PR TBD. **App only.** 1152 tests, eight new.

### What was wrong with the Custom Tab
Task 12.2 opened the gateway with `LaunchMode.inAppBrowserView`, which is
in-app in the technical sense — it overlays the app, it never switches task —
and reads as being thrown out to Chrome: a browser bar, a URL, a share button
and an X. Habib called it on sight. The webview draws the same page under the
app's **own header**, with the gateway's name on it.

### The real gain was not cosmetic
A Custom Tab never reports the URL it closed on, so 12.2 could only wait for
the app to be resumed and then re-read the order. A webview sees every
navigation, so the app now **closes itself** the moment the customer lands
back on `order-received`, instead of leaving them looking at a finished
payment wondering what to press.

`classifyPaymentUrl()` is a pure function with three answers — allow,
finished, delegate — and is the one part of a payment flow that can be pinned
down in a unit test rather than on a device. It matches on the **path**, never
the host: the store's domain differs per deployment and a gateway can host the
return itself, so a hostname check would pass here and fail on somebody's
production site.

### A webview fails silently on half of India's payment methods
A `upi://` or `intent://` link — every UPI app, and most banking apps — cannot
be loaded by a webview, which does nothing at all rather than erroring. That
looks exactly like a dead button. Those schemes are detected and handed to the
system instead, so the payment carries on in the app that owns it.

### What the URL still does not decide
Landing on `order-received` closes the screen; it does **not** mean paid. The
order is re-read and the order decides, exactly as in 12.2. A webview that
believed a URL would eventually tell somebody their money had arrived when it
had not.

### Verified on the device, and one thing was not
On the OnePlus against the live store: Place order → **Razorpay's own checkout
rendered inside the app**, under the "Card / UPI / Net banking" header, with
the store name, `$190` and the customer's email already filled in. Backing out
returned to **Finish your payment** with the order re-read.

**The payment was not completed.** Razorpay's contact step rejected the
synthetic Indian mobile numbers an adb script can type, and getting past it is
gateway validation rather than anything the app owns — a person with the phone
in hand does it in seconds. Everything up to and including the gateway's own
form is verified; the leg from "card entered" to "order paid" is not.

**Retrying did not duplicate the order.** Placing again on an unchanged cart
updated the existing pending order — #66, created 06:28, modified 06:47 —
rather than creating a second one. Recorded in `FINDINGS.md`, because the
obvious fear with a retryable payment screen is a pile of abandoned orders.

## Task 12.2 — paying somewhere else and coming back
Branch `feat/redirect-payment`, PR TBD. **Pro + app.** 1144 tests, seven new.

### The gateway hands back a URL, and that is all it hands back
Probed against the real thing before any app code: a Store API checkout with
Razorpay answers **200**, creates the order as **pending**, and returns
WooCommerce's own order-pay URL with the order key in
`payment_result.redirect_url`. So the app's job is to open that, and to find
out afterwards what happened.

### There is no return to intercept
`LaunchMode.inAppBrowserView` is a Custom Tab on Android and an
`SFSafariViewController` on iOS. **Neither reports the URL it ended on.**
That rules out the usual trick of watching for a return URL, and it is why
this needs no webview package: `url_launcher` was already here for task 14.4's
legal links. **A second reason given at the time was wrong**: PayPal does not
refuse to sign people in inside an embedded webview — task 12.4 put its login
page in one and it worked. The dependency argument stood on its own.

So resuming is the signal and **the order is the answer**. That turns out to
be the better design rather than a consolation: it covers the customer who
killed the browser, paid on a desktop, or never came back, all through one
path, and a stale "paid" can never be inferred from a URL the app guessed at.

### A third state on the order-received screen
An order that is placed but unpaid is neither a success nor a failure. The
kitchen has not started, and "Order placed!" would be the same lie 12.1 took
out of the bank-transfer case — but an error page would be worse, since the
customer may be one tap from finishing. The screen now says **Finish your
payment**, names the gateway in the merchant's own words, and offers Pay now,
**I have already paid** (for a payment made somewhere this app cannot see),
and Back to home.

`needs_payment` is the test here, and this is the one case it is right for:
pending is exactly what it counts. The same field that was useless for 12.1 —
see `FINDINGS.md` — is the correct one here, which is worth knowing before
somebody "fixes" one of the two.

### Two things that would have been bugs
**The redirect travels as a route `extra`, not in the path.** Reopening the
screen cold — from a restored stack, or later from a notification — would
otherwise send a customer back to a payment page they may already have paid,
so a cold open shows the order instead. A test pins it.

**Value before loading**, task 14.8's rule again: resuming invalidates the
order provider, and a refreshing provider is loading *while still holding* its
last value. The screen matched `AsyncLoading()` first, so every return from
the gateway would have replaced the screen with a full-page spinner. Reordered
and pinned by a test that pumps a single frame after a resume.

### Verified as far as the store allowed
On the OnePlus: Razorpay selectable and preselected, order **#66** placed as
pending, the Custom Tab opened on the store's order-pay URL, and closing it
returned to **Finish your payment** with the order re-read.

**The payment itself could not be completed**, and not for an app reason: the
demo store is in WooCommerce's **"coming soon"** site-visibility mode, so a
logged-out browser gets "Food Menu is coming soon" instead of the order-pay
page. The REST API is not gated, which is why the app works at all and why
this never showed up before. Recorded in `FINDINGS.md`: a store in coming-soon
mode cannot take a redirect payment from the app *or* the web.

## Task 12.1 — the two gateways the app could already finish
Branch `feat/offline-gateway-instructions`, PR TBD. **Pro + app.** 1137 tests,
eleven new across three suites.

### Nothing was missing but the words
Bank transfer and cheque have `has_fields` false: WooCommerce collects nothing
for them at checkout, exactly like cash on delivery. The app could always have
carried them to a placed order — what it could not do was tell the customer
what to do next, and an order placed with no account number to pay into is
worse than one that was refused.

The website says it twice, on `woocommerce_thankyou_{$id}` and in the order
email. **Neither fires for a Store API order.** Third time this shape has come
up — 8.9's slot rules and 14.2's pause both hid behind a hook the app does not
travel through — and the fix is the same: publish it as data.

### `needs_payment` is false for exactly the orders that owe money
The payload has carried `needs_payment` since 6.4 and it looks like the right
test. It is not. WooCommerce counts only **pending or failed** as needing
payment (`class-wc-order.php`), and both gateways park the order on **hold**,
so the field reads false for every order that is waiting for a transfer.

`payment_instructions` is answered on paid-or-closed instead: once the money
is in, or the order is cancelled, refunded or failed, there is nothing left to
say. A test pins it — status `on-hold`, `needsPayment` false, instructions
present — because the next person to read that field will think what we did.

### The bank rows come from WooCommerce, not from us
Core renders them as an HTML table, which the app cannot use, but the **option
and the two filters underneath are shared**: `woocommerce_bacs_accounts` and
`woocommerce_bacs_account_fields`, both called with the order id. A store that
customised either for its website gets the same answer in the app.

The sort-code label is country-specific — "Routing number" in the US, "BSB" in
Australia, "IFSC" in India — and core keeps that map in a **private** method,
so it is mirrored with a comment saying so. The labels stay in WooCommerce's
own text domain on purpose: they are its strings, and a translated store has
already translated them.

### Two things the app says differently now
The instructions card is drawn with a brand hairline, because it is the one
thing on a finished order screen the customer still has to act on, and an
order already placed otherwise reads as done.

And the order-received screen no longer tells an unpaid order that **"the
kitchen has your order and is getting started"**. It hasn't, and it isn't: the
order is on hold until the money lands. It now says so.

Labels sit above values rather than beside them. An IBAN in a two-column row
is the exact shape that overflowed at 2.0 text scale in 14.9, and a test
redraws the card at that scale to keep it that way.

### Verified on the live store, not only in tests
Pro deployed to `radiustheme.net/demos/food-menu`, then the OnePlus: bank
transfer selectable for the first time, order **#63** placed, status **on
hold**, and the card on the order screen carrying the store's own instructions
and account lines. `GET /app/payment-methods` answers `supported` for all
three of `cod`, `bacs`, `cheque`.

**One side effect worth knowing.** `default_id()` picks the first *supported*
gateway in the store's own order, so with bank transfer enabled and sorted
above cash on delivery, the app now preselects it. That is the rule working as
written; a store that wants cash first reorders its gateways.

## Task 14.9 — the accessibility audit, run rather than reviewed
Branch `feat/accessibility-pass`, PR TBD. **App only.** 1126 tests, five new
across two suites of their own.

### The audit is a test, not a checklist
`test/a11y/` walks the **shipped router** and asks two questions a customer's
phone asks: does anything fall off the edge at the text size they chose, and
does everything they can tap have a name. Both run on every build from now on,
which is the difference between an audit and a note saying one happened.

Walking the router rather than pumping screens one at a time is what made it
useful: the add-to-cart bar belongs to no screen's own test — the shell paints
it over the dish screen — and that is exactly where the one real defect was.

### Large text: one overflow in the whole app, on the one control that matters
Drawn at 1.0, 1.5 and 2.0 (Android's slider reaches 2.0; iOS goes further).
The dish screen's add bar put its label and running total in one `Row`: half a
pixel over at **1.5**, fifty-eight at 2.0. In debug that is a striped bar; in
**release it is the end of a word quietly cut off**, so which the customer got
depended only on the build they installed.

The label is now `Flexible` and ellipsizes. **The price is not and does not** —
task 14.6's ruling, that a store may choose the words but never whether the
figure the customer is about to be charged is legible.

Everything else survived 2.0, which is the useful half of the answer: these
layouts are already sized from their text, and the one that was not had been
written as a plain `Row` of two `Text`s.

### Screen readers were told "button" six times
The semantics tree, walked for nodes that take a tap and carry no name — the
question TalkBack actually asks, and one a grep for `Semantics(` cannot answer
because it only finds what somebody already thought about.

Six: the quick-add `+` on **every dish card**, both stepper buttons, and
**three separate back buttons**. The back buttons are the lesson — this app
draws its own rather than using an `AppBar`, so none inherited the name a
`BackButton` carries, and the only way off half the screens was an unnamed
tappable.

`QuickAddButton` says what the tap will *do*: a dish needing choices opens the
dish screen rather than adding, and promising "add" there would be a lie told
only to the customer who cannot see that a screen opened instead.

A **tooltip counts as a name** — the address card's `⋮` was reported as a
fault on the first run and is not one.

### Tap targets: measured, recorded, deliberately not changed
Every interactive control in the app is under Material's 48dp and Apple's
44pt — the wishlist heart at 30×30, the quick-add `+` at 34, the steppers and
back buttons at 38–42, the chips and add-on rows 38–40 tall. The full table is
in `FINDINGS.md`.

Ruled 2026-11-17 to leave them. These sizes come from the design rather than
from an oversight, so changing them is a design decision: raising the squares
to 48 makes dish cards taller and the `+` heavier against the card art, and
expanding only the touch area trades a small-target problem for a wrong-target
one where the heart and the `+` sit close together. The two fixes needing no
such decision shipped here; this one is written down for whoever owns the
design.

### Verified as far as the device allowed
The dish screen was checked on the OnePlus at the default text size — the add
bar, the stepper and the back control all draw as before, so the fix cost the
layout nothing.

**The 2.0 case could not be checked on hardware**: this phone refuses
`settings put system font_scale` to adb (`WRITE_SETTINGS` is not grantable to
the shell on ColorOS), so the large-text evidence is the sweep across three
scales rather than a screenshot. Worth a manual pass through Display settings
next time somebody has the phone in hand.

## Task 14.8 — pull to refresh, and a cache deliberately not built
Branch `feat/refresh-gaps`, PR TBD. **App only.** 1121 tests, eleven new.

### Half of this task was already done
Doc A3.11 asks for pull-to-refresh and a cached last menu. The refresh half
was mostly built: the landing menu, the cart, the orders list, the wishlist
and the address book have had a `RefreshIndicator` since their own tasks. The
two screens missing one were **the order detail** — the screen a customer sits
on while the food is coming, and so the one where a pull is worth most — and
**the menu list**, which is where most of the menu is actually browsed. Forms
have none and should not.

### The cache was declined, and that is the decision rather than an omission
Ruled 2026-11-17. The app carries **no persistence package at all**, so
caching the menu is not a code change but a new dependency plus staleness
rules, invalidation on branch and store-config change, and a second source of
truth for what a dish costs. On an app whose purpose is taking orders a stale
price is not a stale pixel. `FINDINGS.md` has the reasoning and the rule for
anyone who revisits it: a cache may paint the screen, never price an order.

### Adding the indicator alone would have shipped a bug
Both screens matched `AsyncLoading()` before the value. Invalidating a
provider puts it back into `AsyncLoading` **while it still holds its previous
value**, so the first arm matched and the screen a customer had just pulled on
was replaced by a full-screen spinner — the list vanishing out from under the
thumb that asked for it to be reloaded.

Matching the value first fixes it, and the two screens order the arms
differently on purpose. The menu puts **error before value**, because a menu
that could not be reloaded should say so and `_Failure` already carries task
11.1's retry. The order detail puts **value before error**, because an order
already drawn is still correct and worth more than an error page; a failed
refresh there is reported with a snack bar instead, since an indicator that
retracts in silence reads as "nothing has changed" rather than "that did not
work". A failed *tracking* refresh stays silent — task 7.3 split those two
requests precisely so one can fail without the other.

### A test caught a refresh that refreshed nothing
`_refresh` was first keyed on `order.id`, the id of the order already loaded,
while the screen watches `orderProvider(orderId)` keyed on the id it was
**routed to**. On the dev store those differ. The indicator turned, the
request went out, it succeeded, and the screen never changed, because what was
invalidated is a provider nobody watches — no error, nothing to notice. The
first test run saw `[64, 62]` where it wanted `[64, 64]`.

### Empty screens are the ones people pull on
A `RefreshIndicator` needs a scrollable child, and the menu list's empty,
dead-end-search and failed states were each a centred box — so the gesture did
nothing on exactly the three screens where somebody is most likely to try it.
`_scrollable` wraps them in a scroll view held to the viewport height, so they
still centre and still pull. The dish list needed
`AlwaysScrollableScrollPhysics` for the same reason: three dishes do not
overscroll on their own.

### Verified on the OnePlus, both screens
Against the dev store, signed in as the seeded customer. Pulling the menu list
turns the indicator **with the dishes still on screen**; pulling an order
turns it with the header, timeline, items and totals all still drawn. That is
the whole of the fix above, and it is the half a widget test can only
approximate.

The tests cover what the device could not: that the server is asked again,
that the customer's search survives a pull, that the empty and failed states
are pullable, that a store without the tracking route is not asked for it, and
that a failed refresh says so.

## Task 14.7 — the store is asked what it has before it is asked for it
Branch `feat/capability-probe`, PR TBD. **App only**, and it needed no plugin
change at all. 1110 tests, forty-three new.

### The app assumed the Pro it was built against
Every `app/*` route the app calls was added by some version of Pro, and a store
runs whatever it has installed. On an older build the route answered 404 and the
app reported a **failure** for a feature that store simply does not have —
"That is no longer available." in front of a wishlist the plugin never shipped,
an error page where Orders should be. Doc C4 asks for the opposite: a missing
endpoint should hide a feature, not fail.

This was a live cost rather than a hypothetical. Reading the demo site's REST
index this morning settled how much: **five** of the twenty-seven routes the app
calls. That store has since been updated and now serves all twenty-seven, which
lifts the standing limit on what the iPhone can test — but it is why the task
exists, and the five-route reading is kept as a fixture.

### One request, to a route that predates everything
`GET /wp-json/fmp/v1` — the plugin's REST **namespace index**, which WordPress
registers for every namespace and which lists every route in it whatever
version registered them. `CapabilityProbe` reads it once at launch,
`storeCapabilitiesProvider` holds it, `capabilitiesProvider` is the plain value
widgets read.

The obvious alternative — a `capabilities` array on 14.3's `/app/config` —
cannot work, and `FINDINGS.md` has why: a Pro too old to have the route is too
old to publish the list, so the stores needing the answer are the ones unable
to give it.

### `PluginRoute` is the app's half of the contract
One enum value per route the app calls, twenty-seven of them, each naming the
route with its path parameters written `{}`. Both sides normalise to that: the
index publishes `/fmp/v1/app/orders/(?P<id>\d+)/tracking`, a request carries
`app/orders/42/tracking`. A test asserts the dev store has every one of them,
so a typo in a template fails the suite instead of hiding a feature.

**Features ask about features, not routes.** `StoreCapabilities` exposes
`hasWishlist`, `canOrder`, `hasAddressBook` and a dozen more, because a feature
is usually more than one route — the wishlist needs its collection *and* its
item route, or the heart fills and cannot be emptied; the address book needs
`app/me` *and* `app/address-fields`, or there is no form to draw.

### Three states, and the third is the interesting one
`fromIndex` is authoritative both ways. `absent` — the namespace itself is not
registered — means no Food Menu plugin at all, the one case where hiding
everything is honest. Anything else is `unknown`, which **assumes every feature
is present**, so a dropped connection at launch cannot strip the app down to a
menu. Same ruling `StoreConfig.unknown` makes about ordering.

### The fallback keys on the code, not the status
`CapabilityInterceptor` watches for `code: rest_no_route` on a plugin URL and
records the route as missing. **Not the 404** — WordPress answers 404 both for
an unregistered route and for a dish that has been deleted, and keying on the
status would disable add-ons for the session because one product was removed.
It changes no response: the request still fails and whoever made it still
decides what to draw, because swallowing it would leave a screen waiting
forever.

### What hides, and what stays
Account rows are drawn only where the route behind them exists, which is what
closes those features — each of those screens is reachable from there and
nowhere else. Sign-in disappears where there are no auth routes. Reviews stay
**readable** where they cannot be written, since the list is the Store API's.
`canOrder` wants order types, slots and gateways together: without them the
checkout would refuse the order at the last step, so the app says so on the
first screen instead.

### What was verified, and how
The fixtures are captured, not invented — read from the dev store and from the
demo on 2026-11-17 and pasted verbatim, regex groups and all. A fake that
agrees with the enum by construction proves nothing.

**On the OnePlus, against the dev store** (all twenty-seven routes): the menu,
the promotion carousel, the wishlist hearts and every tab draw exactly as
before, and the signed-out Sign in button is live because the store has the
auth routes. That is the regression half — a full store must not lose anything
to this change. The legal rows are absent there because the dev store publishes
neither policy URL, which is task 14.4's own behaviour and was checked against
`/app/config` rather than assumed.

**The hiding half is covered by tests, not by a device.** Both stores now serve
every route, so there is no longer a real store that demonstrates it; the
five-route fixture drives widget tests for the heart, the account rows, sign-in,
order history and reorder instead. Worth re-checking on hardware the next time a
store on an older Pro is in reach.

## Task 14.6 — Price Label, reachable at last
Branch `feat/price-label`, PRs TBD. **Free + Pro + app**, the first task to
touch all three. 1067 tests, nine new.

### The feature existed and no ordering store could use it
Free 6.0.9 added Price Label — optional text shown instead of the price — and
bound it to the `food-menu` post type: the metabox registered for that type,
and `Fns::get_price_label()` returned `''` for anything else. A store in
**online-ordering mode has no `food-menu` posts at all**; its menu is
WooCommerce products. So the feature was unreachable for exactly the stores
that take orders, and the vendor's own doc then asked the app to read
`_tlp_fm_price_label` *on products*.

`Fns::price_label_post_types()` now answers `food-menu` plus `product` when
WooCommerce is active, behind a filter, and both the metabox and the getter
go through it. `save()` needed no change — it was already nonce and
`edit_post` only, with no post type in it.

**Additive, and checked as such.** A product with no label behaves exactly as
before, and WooCommerce's own shop pages never run the
`rtfm_food_price_modifier` filter this feeds — so nothing outside Food Menu's
own layouts moves for any existing site.

### Pro publishes it, carefully
`price_label` joins the product payload beside `ingredients` and `nutrition`,
read through `method_exists()` rather than a version check: Price Label
arrived in free 6.0.9, and calling the helper blind on an older free plugin
would fatal **the whole products endpoint** rather than drop one optional
field.

### The app shows words where a number was
The label replaces the entire price block — range, struck price and the row's
"options" hint included — on the dish card, the dish row and the dish screen.
A label beside a number is two answers to one question, and the store already
chose which it wants read. Printed exactly as typed, with no currency symbol
added: the store wrote the whole string.

**`Add to cart` still shows the real price**, and that is deliberate. The
label is a listing device; the customer must always see what they will be
charged, and the cart, the totals and every sum in the app still use
`prices`. Confirmed on the device: "Small 5.95 | Large 6.50" on the dish
screen above an "Add to cart $4.50" button.

### Verified end to end
Set on a real product through the plugin, read back by
`Fns::get_price_label()`, published on `/wc/store/v1/products`, and drawn on
the OnePlus on both the list and the dish screen. The label was removed from
the dev store afterwards.

## Task 14.5 — sort and filter, and a button behind the cart bar
Branch `feat/menu-filters`, PR TBD. **App only.** 1058 tests, sixteen new.

### What the server already did
Nothing here needed the plugin. `GET /wc/store/v1/products` takes `tag` as
comma-separated ids and `orderby` from a fixed set, and the dev store answered
all of it before a line was written: `tag=22` gave 5 dishes, `tag=22,24` gave
7, and `orderby=nonsense` gave **400**.

That last one shapes the design. `MenuSort.storeOrder` sends **no** `orderby`
rather than an empty one, and the enum is the only place a WooCommerce sort
name is spelled, with a test asserting every value names a real one — a typo
there is a screen that cannot load, not a list in the wrong order.

### One state change, one request
The sheet holds a draft and commits on Apply. Four taps on the way to one
filter would otherwise be four refetches, which on a slow connection is the
difference between a filter and a stutter.

`tagAndSort()` builds the parameters in one function because **`loadMore` has
to ask the same question as page one**. A `loadMore` that forgets the filter
fetches page two of a different list, and what arrives looks like duplicated
or missing dishes rather than a missing parameter — so there is a test that
walks every page past the first and demands the tags on each.

### The server ORs the tags, and everything says so
Two tags **widen** the list. The sheet says "Dishes with any of these", the
`MenuQuery` field says it, and the fake repository ORs them too — a fake that
ANDed them would make a passing test of a filter that behaves the opposite way
against the real server.

`MenuQuery` also had to compare by value, not identity: the controller
rebuilds on every query change, so a `Set` compared by reference would refetch
the same list on every tap.

### The phone found the layout bug the tests cannot
The sheet looked right in tests and came up on the device with **the Show
dishes button completely hidden behind the floating cart bar**. The shell
paints that bar in a `Stack` above its own navigator, so a sheet from the
inner navigator opens underneath it.

`BranchPickerSheet` had already hit this and solved it with
`useRootNavigator: true`; this now does the same, pointing at that precedent.
A widget test pumps the list screen without the shell, so the bar is not there
to collide with — which is exactly why this class of bug only ever shows up on
a device.

### Verified against the live store
28 dishes unfiltered, **5** with Vegetarian — the number the API probe
predicted — priced $4.50, $6.25, $8.50 in that order under "Price: low to
high", with the filter button carrying its dot.

## Task 14.4 — the policy a draft page hides
Branch `feat/review-surface`, PR TBD. **Pro + app.** 1042 tests, seven new.

### The page WordPress ships, and never publishes
`GET /app/config` gained `privacy_policy_url` and `terms_url`. The policy
comes from `get_privacy_policy_url()` rather than the option behind it,
because **WordPress creates that page as a draft on every install** and the
function reports nothing until somebody publishes it. The dev store proved
it: page 3, titled Privacy Policy, status `draft`, and the option set.

That is the behaviour the app wants — a store with no published policy gets no
row, which beats a link to a 404 in the one place a store reviewer will try.
It also makes a release dependency that was not written down anywhere:
**both consoles require a reachable policy URL**, so a store shipping this app
has to publish one. It is in the plan's open dependencies and in
`STORE-SUBMISSION.md` now.

### The first external link the app has ever opened
`url_launcher`, and an Android `<queries>` block for `http`/`https` VIEW
intents. Without the block, API 30+ hides which activities handle the intent,
`canLaunchUrl` answers false, and the row would have disappeared on exactly
the devices most customers are on — while working perfectly on the older ones
a developer might happen to test.

### Reachable without an account, which is the point
The first build put the rows on the account screen, which renders the
signed-out state for anyone not logged in — so a reviewer who never makes an
account could not find the policy at all. Caught by opening the app on the
phone and looking at it. They are now on both states, and the signed-out one
has a test of its own.

The card draws **nothing** when the store has published nothing, and owns the
spacing below it for the same reason: that is the common store, so a stray gap
where a card is not would show on more screens than the card itself.

### The answers, written down
`docs/STORE-SUBMISSION.md` is the App Privacy and Data safety form, filled in
from the code rather than from memory: what the app collects, what it does not
(no analytics, no crash reporting, no advertising, no third-party collector —
`pubspec.yaml` is the evidence), the deletion flow 14.1 built, and the two
permissions the app declares. Two open questions go with it, both for whoever
submits: who the data controller is when the customer's data lives on the
restaurant's own site, and whether there is one listing or one per store.

Verified on the OnePlus: the dev store's policy published, the row appearing
on the signed-out account screen, and the tap opening the page in Chrome. The
page was put back to draft afterwards.

## Task 14.3 — the store, in one request, and the red that is not quite AA
Branch `feat/store-config`, PR TBD. **Pro + app.** 1035 tests, twenty-four new.

### `GET /app/config`
The app learned the store a piece at a time and had no answer at all to the
questions that come before any of it: whose restaurant is this, what does it
look like, can it take an order. One public route now says so at launch.

**It is the one route that answers for a store it would otherwise refuse.**
Every other `app/*` route returns 403 on a display-only store (task 8.7),
which is the right floor and tells the customer nothing until they are already
inside. `orderingDisabledProvider` now asks plainly and believes the answer,
falling back to inferring it from the 403 when the store's Pro is too old to
have the route — which is task 14.7's rule, arriving early because this is the
first endpoint that can 404 on a working store.

**The pause is deliberately not in it.** Task 14.2's `ordering_paused` stays on
`/order-types`, which the checkout re-reads. This payload is fetched once at
launch, so a pause that starts twenty minutes later would not be in it. A
launch-time read is the wrong home for an answer that must be fresh at
checkout: one fact, one place.

### The appearance ruling, and what it cost
Ruled: the app takes the store's **logo and primary colour** and owns
everything else. The plugins have **48 colour settings** between them — button
hover borders, category backgrounds, add-to-cart states — and every one of
them describes a WordPress layout this app does not have. Two fields are the
store's identity; forty-six are its stylesheet.

The colour moves `brand`, `brandPressed` and `tint` together, because all
three *are* the brand — leaving `tint` on the app's red while `brand` went blue
would put two unrelated colours on one screen — and it is the same in both
modes, as the design's own red is.

**The app draws white on the brand everywhere**, so honouring a pale colour had
two possible answers: flip every foreground, or keep white and darken the
colour. Flipping meant a derived `onBrand` threaded through some twenty-five
call sites and an app that looks nothing like the design for anyone who picked
a light hue. `BrandColor` takes the second: the hue is the store's, the
legibility is ours.

### The threshold had to be measured, not assumed
The obvious bar is WCAG AA at 4.5:1. Written that way, the first test failed —
and the colour that failed it was **the app's own red**. `#fc202e` comes to
**3.9:1** against white, so a 4.5 bar would have quietly darkened the design's
own colour on every screen, inside a task about honouring somebody else's.

The bar is 3.0, which is AA for large text and UI components, and that is what
the brand is: a background for button labels, header text and badges. A store
colour between 3.0 and 4.5 now reads exactly as well as the app's own does
today, which is the honest promise. **Whether the design's red should move at
all is task 14.9's question**, and it is now on the record as a measured number
rather than an assumption.

### Verified on the OnePlus
The dev store set to `#1a73e8` with a logo, and the whole app came up in the
store's blue — header, banners, the selected chip, "See all", the cart bar and
the tab badge — with the logo on the header and every white still legible.
Settings put back afterwards; the payload reads `#fc202e` and an empty logo
again.

One thing the screenshots nearly cost an hour: a red badge over the chips row
that was **a Messenger chat bubble floating above the app**, not the app. It
gave itself away by staying in the same place while the content behind it
changed.

## Task 14.2 — the pause the app could not see
Branch `feat/pause-guard`, PR TBD. **Pro + app.** 1011 tests, thirteen new.

### The third rule the website guards on a path the app does not travel
Staff stop the store taking orders from the Kitchen Monitor, outright or for a
scheduled window. The website honours it in exactly one place —
`KitchenMonitorController::block_checkout_if_paused()` on
**`woocommerce_checkout_process`**, reading `$_POST['fmp_order_time_type']` and
the classic checkout's date and time fields. The Store API fires neither, so a
paused store **took app orders**, and its pause message never reached the
customer either.

After 8.3 (purchasability) and 8.9 (slot validation), this is the third of the
same shape, found by the axis `FINDINGS.md` already names: `add_action` on a
WooCommerce checkout hook, diffed against what the Store API fires.

`AppPauseGuard` follows 8.9 exactly — same hook, handed the request and
running before payment, gated on `X-FMP-App` so the website's own block
checkout keeps the hole it has, which is not this project's call to close.
Priority **4**, one ahead of the slot guard: "the kitchen has stopped taking
orders" is the truer answer than "that time has gone", because a paused store
would refuse the next slot too.

### The window is judged against the order's slot, not the clock
A scheduled pause says when the kitchen will be shut. So an order placed now
for a time outside the window is fine, and one placed now for a time inside it
is not — which is what the website does with its own posted date and time, and
the only part of this that is not a straight read. An order with no time is as
soon as possible, so it is for now.

Two deliberate differences from the website's copy. It **does not clear** an
expired schedule, because a read path that rewrites store settings is a
surprise and an expired window refuses nothing either way; the website still
clears it. And the decision is duplicated rather than extracted into something
both call, because extracting it would change the path live stores already
check out through — the same call, and the same reason, as
`AccountSecurityApi::validate_password()`.

### Saying so before the customer fills anything in
`ordering_paused` and the store's own `pause_message` ride on
`GET /app/order-types`, which is already fetched before the checkout is drawn,
so the answer costs no extra round trip. `checkoutReadinessProvider` blocks on
it **before** the order type, the slot and the address — asking a customer to
pick a time and add an address at a restaurant that is closed would be
collecting what cannot be used.

Both defaults are open: a store on an older Pro sends neither field and is
treated as taking orders. A missing endpoint hides a feature; it does not
close a restaurant.

The read side answers for **now**; the guard answers for the **chosen slot**.
That difference is the design, not a gap — a scheduled pause can cover a time
the payload knows nothing about, and can have lifted by the time the customer
is served.

### A pause that starts mid-checkout
`fmp_ordering_paused` is its own `CheckoutFailureKind`, not a slot failure and
not a payment one: nothing the customer can change fixes it, and the time is
not the problem. It offers no retry, and the screen re-reads the store on it —
otherwise the banner says the kitchen is closed above a button that still
invites another attempt.

### Verified on the dev store, then on the OnePlus
Fifteen assertions on the decision itself: global pause, a pause feature
switched off lifting a stale pause, a window judged from inside, after and
before, an expired window, an unreadable one, the default wording, and the
`order-types` payload agreeing with all of it. Seven more on the guard: on the
right hook at the right priority, refusing an app order, **leaving a non-app
request alone**, and the window judged against the slot.

Then on the phone, against the dev site: the store paused, the app
force-stopped to drop the cached payload, and Place order answered with the
store's own sentence — *"Our kitchen is closed right now. Please order after
6pm."* — before anything was sent. Worth recording that the first two attempts
showed nothing at all, and the reason was the dev store's **required checkout
field** from task 8.2 sitting below the fold: the form validates before
readiness is consulted, which is the right order and looks like a dead button
until you scroll.

## Task 14.1 — account deletion, and the token that never arrived
Branch `feat/delete-account`, PR TBD. **Pro + app.** 998 tests, twelve new.

### The route runs WordPress's erasers instead of inventing a policy
`POST fmp/v1/app/auth/delete-account` joins task 3.10's group: current
password on top of a valid token, rate limited per account, and a refusal for
any account with `edit_posts`, `manage_woocommerce`, `manage_options` or super
admin — deleting the shop's own manager from a phone on a password alone is
not what the stores are asking for.

What it then does is call `wp_privacy_personal_data_erasers`, the same set the
admin's erasure request walks. Two things come free with that and neither
would have if this had written its own deletion:

- the store's **`woocommerce_erasure_request_removes_order_data`** setting
  decides whether an order keeps the customer's name and address, exactly as
  it does on the website;
- an extension that registered an eraser runs without this route knowing it
  exists.

**Orders are never deleted** either way — they are the store's accounting
records, and the customer's name is the only part of one that was ever theirs.
`wp_delete_user()` needs `wp-admin/includes/user.php`, which a REST request
never loads; on multisite the account can belong to other stores, so it is
removed from this blog rather than the network.

### The sentence is the server's, because only the server knows
Whether past orders keep their details is a store setting, and a customer
deleting their account is entitled to hear which way it went. So the route
composes the sentence and the app prints it verbatim — the same rule the
payment section already follows for a gateway's title. Three outcomes: no
orders, orders kept whole, orders stripped.

An earlier version derived that sentence from the erasers' own
`items_removed` / `items_retained` flags, and the device probe caught it
lying: the *downloads* eraser retains by default, which flipped the whole
message to "your orders stay with the store" on a store that had just
anonymised them. The flags are an aggregate over every eraser and say nothing
about orders specifically. It now counts the customer's orders before erasing
— afterwards they no longer answer to the customer, which is the point — and
reads the setting.

### Two defects found on the way
**A deleted customer's dish review kept their name.** WooCommerce hides
product reviews from every comment query that does not ask for them by name,
and core's comment eraser asks with `author_email` and nothing else. So the
registered erasers never saw them. There is now a pass that queries with
`post_type => 'product'` — the documented opt-in — and anonymises the same
fields core does, through core's own `wp_anonymize_comment` filter. It covers
reviews found by email *and* by user id, since a customer who changed their
address after reviewing is still the author. See `FINDINGS.md`; it affects the
website's own erasure request in exactly the same way.

**An eraser that erases shrinks what it pages through.** WooCommerce finds
orders *by this customer*, and an anonymised order is no longer one, so the
records behind the page just handled move up into it and asking for page 2
steps straight over them. The loop only advances the page when a pass removed
nothing.

### Verified on the dev store, then on the OnePlus
A probe seeded a customer with an order, a review and an issued token, and ran
the route both ways round the order-data setting: 20 assertions, including the
wrong password refused, the shop manager refused, the order surviving, the
details anonymised or kept to match the setting, the review anonymised in both
cases, and the tokens gone. It restores the setting and removes everything it
seeded.

### Then the phone found the bug all of that could not
Ten green tests, a clean analyze and twenty passing probe assertions, and the
feature did not work on a device: the first real tap answered **"You must be
signed in to do that."**

`AuthInterceptor` stripped the `Authorization` header from **every** path
under `/fmp/v1/app/auth/`. True of the four routes there when it was written;
task 3.10 added four more and three of them need the token. So
`change-password` and `change-email` **have been broken since task 3.11**, and
`delete-account` was born that way. Confirmed on the device by running change
password, which failed identically.

The rule is now a named list of the routes that take no customer, and the
interceptor's test walks the other three demanding the header — the old test
asserted only the exclusions, so it could never fail when a route was added to
the prefix. See `FINDINGS.md`.

With that fixed, the whole flow ran on the OnePlus against the dev site: wrong
password refused on its own field, confirmation dialog, deletion, pop back to
a signed-out Account screen and the server's own sentence in the snackbar.
Server side afterwards: user gone, order surviving and detached, review
anonymised, tokens gone — nine assertions. The seeded order, review and
customer were removed afterwards and the store is back to the 2 users and 11
orders it started with.

## Task 11.4 — material_ui, and the transition it nearly cost
Branch `chore/material-ui`, PR #79. **App only.** 986 tests, one new.

### The import swap was the easy half
115 imports from `package:flutter/material.dart` to
`package:material_ui/material_ui.dart`, and `analysis_options.yaml`'s
`deprecated_member_use` suppression deleted with them — 11.3 put it there and
this takes it out, so `flutter analyze` is honest again. Clean on the first
pass.

### What it nearly cost, silently
**go_router picks its page type by looking for a `MaterialApp` by exact
type**, and falls back to `NoTransitionPage` for every route when it cannot
find one. All twenty routes here use `builder:`, so all twenty go through
that lookup — and `material_ui`'s `MaterialApp` is not the SDK's class.

Measured on the same journey:

```
go_router 17.5.0 → [NoTransitionPage<void>, NoTransitionPage<void>]
go_router 18.1.4 → [MaterialPage<void>, MaterialPage<void>]
```

**The whole suite passed either way.** Every test navigates with
`pumpAndSettle`, and a cut settles as well as a transition, so 985 tests were
blind to the app losing every animation it has.

go_router 18.0.0 migrated to `material_ui` itself and needs Flutter 3.44+,
which 11.3 had just brought in — so the bump belongs with the swap, not after
it.

### The new test
`test/journeys/route_transition_test.dart` reads the page types off the live
`Navigator`s after a push and fails on `NoTransitionPage`. Checked both ways:
it fails on go_router 17.5.0 and passes on 18.1.4, so it is pinning the thing
it claims to.

A first attempt asserted "two `Scaffold`s are alive mid-transition" and passed
under **both** versions — the shell route has a `Scaffold` of its own, so the
count was never one. Worth recording: a test that cannot fail is worse than no
test, and the only way to know which one you wrote is to run it against the
broken state.

## Task 11.3 — the riverpod assertion was riverpod's, and already fixed
Branch `fix/riverpod-scope-refresh`, PR #78. **App only.** 985 tests, all
passing with nothing filtered.

### The answer was a changelog, not a refactor
Task 11.2 left two debug-only assertions and a guess at the fix: stop
`_Header` watching `slotsProvider`. It also left an instruction to check
upstream first, and that is what settled it. flutter_riverpod had already
fixed both — 3.4.0 ("flushing a provider inside Widget lifecycle"), 3.4.2 and
3.5.0 ("resuming a consumer with a diamond-shaped provider dependency graph",
which is case 1 exactly).

The guess would have been the wrong change. Nothing in the slot chain calls
`invalidateSelf`, and `_Header` is a `ConsumerWidget` watching in `build` —
the documented way to use riverpod. It would have moved the symptom.

**Proved before and after.** Switching the filter off on 3.3.2 fails 3 of the
12 journeys, with the two stacks `FINDINGS.md` describes. On 3.5.0, with the
filter deleted rather than disabled, all 12 pass.

### What it cost
flutter_riverpod 3.4.1+ needs Dart 3.12, so this moved the project to
**Flutter 3.50.0 (Dart 3.14.0)** from 3.41.6, and the Android toolchain with
it: Gradle 9.5.0, AGP 9.3.1, KGP 2.4.20, `jvmTarget` out of `kotlinOptions`
and into a top-level `kotlin` block, because AGP 9 makes those deprecations
errors. See `FINDINGS.md`.

### Two defects of our own, found by the newer SDK
- **The address sheet's rows had no ink.** Its `ListTile`s sat inside a
  coloured `DecoratedBox`, so the splash painted on the Material *underneath*
  it and was covered. Tapping an address worked and looked like nothing had
  happened. A `Material` with the same colour and radius replaces the box.
- **Five constructors** assigned a parameter to a field by hand where Dart
  3.14 takes `required this._field` directly.

### The filter is gone, not disabled
`JourneyHarness.run` keeps its zone guard — riverpod hands these to the zone,
where `tester.takeException` cannot see them, so without it a journey could
trip a framework assertion on every run and still report green — but it now
**fails on everything**. A recurrence fails the suite.

### On the phone
Walked on the OnePlus against the dev site, because that is where 11.2 found
them: dish → add to cart → pop to menu (case 1), and cart → checkout → back →
change quantity → checkout (case 2). Both paths, plus the address sheet,
produced **no assertion in 302 lines of log**. The dev site's LAN IP had
moved; `LOCAL_DEV.md` now has the current one.

## Task 11.2 — journeys, and what the suite was measuring text with
Branch `test/journeys`, PR #77. **App only.** 12 new tests, 986 in total.

### What the audit found
The four areas this task names were already covered thoroughly — at unit and
single-screen level. 81 test files, 974 tests, every screen with its own file.
What none of them could do is prove two screens **connect**: each pumps one
screen with a *stub* where the next one belongs, so the cart's `Go to
checkout` had never been pressed in a test at all, and a handoff could be
broken in the shipped router with the whole suite green.

So the gap was a layer, not a list of missing cases. `test/journeys/` pumps
`FoodMenuApp` itself — the real router, the shell, every provider — and walks
the app as a customer does.

### The journeys
One captured order runs the length of it: dish 25 at $3.25, `Medium 12"` at
$2.50, `Mushrooms` twice at $0.75, a note, two of them. That is
`cart_with_addons.json`, a real response from the dev store, and
`product_addons.json` is the same dish's groups — so the dish screen's running
total, the cart line and the checkout summary are all checked against the
*same* capture. The app's own preview reaching $14.50 and the plugin's line
total being $14.50 is now one assertion apart.

Twelve tests over four areas: the whole path from menu to order received, the
quick add that skips the dish screen, the cart→checkout handoff and the total
it carries, slots following the cart across screens, the pickup switch, and
signing in from the middle of a checkout and coming back to the order.

### The font the whole suite had been measuring with
Pumping the real app at a real phone width turned up two overflows — the dish
screen's add bar by 51px, the reviews message by 34px — with nothing exotic in
them. Both are the **fallback test font**, which is wider than Plus Jakarta
Sans; loading the real font through a `FontLoader` and pumping the identical
tree overflows neither.

So every layout assertion in the suite had been measured against a typeface
the app never uses. `test/flutter_test_config.dart` now loads the font for
every test file, and **all 974 existing tests passed unchanged** — the
expected direction, since they had been passing with less room than the app
really has. The dangerous direction is the other one: a row that only just
fits under the fallback font passes a no-overflow test while being broken on
a phone.

### Two framework assertions, and one that is worth a task
Navigating the real app trips a debug-only `setState() ... called during
build` on the provider scope, by two routes: popping a route whose provider
went dirty behind it (riverpod resuming a paused subscription inside
`didUpdateWidget`), and `_Header` watching `slotsProvider` after the cart
changed. Neither has app code on the stack between the assertion and
riverpod's own frames, and a plain `ProviderScope` wired as `main.dart` wires
it reproduces both.

`journeyTest` filters exactly those two in a zone — riverpod hands them to the
zone, not to `FlutterError.onError`, so `takeException` cannot reach them —
matching on a frame app code cannot produce, so a real `setState` during build
still fails. **Flagged in `FINDINGS.md` as deserving its own task**, not a
quiet workaround: in debug they log on every add to the cart.

### Not verified on the device
Nothing here changes the UI, so there was nothing to look at — but the one
open question the device *could* settle (whether those assertions show up in
logcat during ordinary use) is unanswered: starting the LAN-bound dev server
was refused by the sandbox.

## Task 11.1 — the error paths, and the one defect under all of them
Branch `fix/error-paths`, PR #76. **App only.** 5 new tests, 974 in total.

### What the audit found
The error paths were in better shape than the plan's one-liner assumed: every
list screen already had an error state, empty states existed everywhere, and
timeouts were set. `FINDINGS.md` lists what is already done so a future pass
starts from there.

Underneath all of it was one defect. **A `SocketException` arrived as
`ApiFailure.unknown`** — dio reserves `connectionError` for a narrow set of
cases, and a dropped Wi-Fi, a DNS failure, a server that is not running and a
failed TLS handshake all land in `unknown`. Measured: `retryable=false`,
message `"Something went wrong."`

So the commonest failure on a phone read as a generic fault **and was offered
no retry anywhere**, because every surface gates its retry on `isRetryable`.
One arm in one switch fixed the wording and the retry on every screen at
once.

### Two dead ends closed
The paginated **menu list** screen — reached by opening a category or
searching — showed a cloud icon, a sentence and nothing to tap. So did the
**dish** screen, which lost the dish the customer had picked. Both now offer
a retry; the dish screen does not on a 404, where asking again fetches the
same answer.

### Verified on the OnePlus
Run against an unreachable host: the menu screen showed *"Could not reach the
server. Check your connection."* with *"Pull down to try again."*, and the
menu list screen showed the same sentence with a **Try again** button where
it previously had nothing. Before this task both would have said "Something
went wrong."

### No connectivity package, deliberately
`connectivity_plus` and a persistent offline banner would add a dependency, an
Android permission for 13.1 to audit, and a new way to be wrong — the plugins
report a captive portal as connected, so the banner would be missing exactly
when it is needed. Per-screen truth beats a global claim. In `FINDINGS.md`,
and worth revisiting only if asked.

## Task 10.2 — the checkout draws what the store asked for
Branch `feat/checkout-sections`, PR #75. Plugin half in food-menu-pro#35.
**App + Pro**. 11 new tests, 969 in total. **Phase 10 is down to push.**

### What landed
`GET /app/checkout-fields` gains `sections` and `texts`. The checkout draws
the pickup/delivery switch, the pickup branch card, the order notes field and
its tip row as the store asked, and uses the store's heading, terms sentence
and Place order label where it set them.

### The open question answered itself
It had been carried for three tasks: honour the toggles unconditionally, or
only when the custom checkout is on? The settings screen renders the whole
block inside `{ fmp_enable_custom_checkout === 'on' && ( … ) }`, so a store
that never enabled it **has never seen those switches** — and
`show_order_type`, `show_your_location` and `show_tips` all default to
**off**. Unconditional would have emptied the checkout of every store that
never opened that section. Measured: custom checkout on and nothing else
touched already returns three `false`s.

So the server sends everything-shown unless the custom checkout is on, and
the open dependency in `PLAN.md` is closed by evidence rather than a
judgement call.

### Three of the eight are deliberately not honoured
`show_additional_info` already arrives as the fields' own `enabled`, and is
the one toggle the plugin itself never gated. `show_shipping_address` hides a
*separate* shipping card on the website while billing still collects an
address — the app's one address card does both jobs, so honouring it would
leave a delivery order with nowhere to send the food. `show_coupon` and
`show_order_bumps` are v2.

The **texts** are not gated at all: content, not layout.

### Verified on the OnePlus
Custom checkout on with order type, notes and tips hidden and all three texts
set: the header read **Almost there**, the button **Send it**, the terms line
**"By ordering you accept our kitchen terms."**, the Pickup/Delivery pills
were gone while the times and the "Delivery · ASAP" subtitle stayed, the
notes field was gone from Contact details, and the tip row was gone — with
Additional information and the delivery address still drawn. Settings
restored afterwards.

### Four things worth not re-learning
In `FINDINGS.md`: that a value behind a conditional in the admin UI is a
default and not an answer, and treating it as one inverts the store's intent;
why each of the three unhonoured toggles is unhonoured; why the texts are not
gated when the toggles are; and that hiding the tip row does not remove a tip
already on the cart, which is the website's shape too.

## Device pass — 8.9, 10.1 and 10.3 on the OnePlus
Branch `fix/device-pass-10`, PR #74. **App only.** 2 new tests, 958 in total.

Three tasks had shipped without one, for the same reason each time: the iPhone
points at the live demo site, which runs the released plugin. With the OnePlus
attached, all three were run against the dev site.

### What held up
- **8.9** — picked a 10:00 delivery slot, moved the store's delivery window to
  12:00 underneath it, tapped Place order. The banner: *"That time is no
  longer available. Please choose another."* with the refreshed times below
  and ASAP reselected. **No order placed.**
- **10.1** — hid `image`, `taxonomy` and `reviews`. The photo went and the
  close button and heart survived in their own row; the rating line, the
  review list and *Write a review* all disappeared; price, description and the
  add bar stayed.
- **10.3** — the three seeded reviews with their own stars and the store's
  dates; a five-star review written and submitted; the snackbar read *"Thanks
  for your review. It will appear once the store has approved it."* and the
  list correctly did **not** reload. Server side: held for moderation, with
  `rating=5` on the comment.

Also seen in passing: switching Delivery → Pickup dropped the total from
$29.77 to $24.82, which is task 8.6 still correct.

### Two defects found, both fixed here
- **The review form printed the same sentence twice** — once as the field's
  error, once in the banner — and reported a missing *rating* under the text
  box. The test had asserted `findsWidgets`, which two satisfies.
- **The dish card stopped halfway down the screen** once enough was hidden,
  leaving a black void above the add bar. `SliverToBoxAdapter` takes its
  child's height; it is now `SliverFillRemaining(hasScrollBody: false)`. Not
  strictly a 10.1 bug — a dish with no description would always have done it —
  but 10.1 is what made it easy to reach.

### The lesson, in `FINDINGS.md`
Both defects were inside code the tests covered. `findsWidgets` is the wrong
matcher for anything that should appear once, and a layout that depends on
having enough content needs a case with too little.

## Task 10.3 — reviews can be read, and left
Branch `feat/reviews`, PR #73. Plugin half in food-menu-pro#34.
**App + Pro**, not `app` as the plan had it. 25 new tests, 956 in total.

### What landed
The dish screen gains a reviews section: the list, a verified-order mark, a
"show more" for the rest, and a form for leaving one. Reading is
`wc/store/v1/products/reviews`, which is public and needed no plugin code.
Writing is `POST /app/products/{id}/reviews`, which had to be built — see
below.

The store's review settings ride on the product payload, so the form asks for
stars only where the store collects them and marks the rating optional where
it is. Whether *this* customer qualifies under "verified owners only" is not
claimed: the condition is stated and the server's refusal is shown verbatim.

### Why it needed Pro, which the plan had not expected
There is no way for a customer to write a review over REST. The Store API's
review route registers `READABLE` and nothing else, and WooCommerce's own
`wc/v3/products/reviews` create maps to `edit_products` — a shop manager
capability. So the route is new.

It also re-implements three of WooCommerce's own rules, because all three read
`$_POST` and two answer by calling `wp_die()`: verified owners, the required
rating, and storing the rating at all. What it does **not** re-implement is
approval — `wp_new_comment()` runs WordPress's own checks and the route
reports what they decided.

### Measured on the dev site
Every path through the real route, as a real customer, cleaning up after
itself: a rated review accepted (**and held**, correctly, because
`comment_previously_approved` holds a customer's first one), a missing rating
refused, a rating of 6 refused, an empty review refused, a dish that does not
exist 404, no bearer 401, and "verified owners only" refused for a customer
who had not ordered it.

### No device pass
Third task running. Same reason: the iPhone points at the demo site, which
runs the released plugin. This one adds a form a customer types into, so it
needs one.

### Seven things worth not re-learning
In `FINDINGS.md`: that no REST door exists for a customer review and why; the
three `$_POST`-bound rules and the two `wp_die()`s; that the rating has to be
stored *after* the comment count has already been cleared, so the transients
need clearing twice or the dish keeps its old average; that a customer's first
review is held and the app has to say which; that `product_id` on the reviews
route is a comma-separated string and an array is a 400; that repeat reviews
are allowed because the website allows them; and the Riverpod 3 family
notifier shape, plus the default retry that hid an error state from a test.

## Task 10.1 — the dish screen honours the sections the store switched off
Branch `feat/detail-sections`, PR #72. Plugin half in food-menu-pro#33.
**App + Pro**. 11 new tests, 931 in total.

### What landed
The product payload gains a `sections` block on the `food-menu-pro` extension
— eight booleans, **effective per dish**: the store's `hide_options` already
combined with what the dish has, so `description` is false on a dish with no
text and `reviews` false where comments are closed. The app keeps no second
copy of the website's conditions. Absence means shown, per key, so a store on
an older plugin keeps the screen it had.

The dish screen then drops the image, the price, the food tags, the
description, the ingredients, the nutrition and anything about reviews as the
store asked.

### Three things the plan had wrong, and one it could not have known
- **It is one setting, not eight.** There is no `hide_price` anywhere;
  `hide_options` is an array of section names, read in five places on the
  website.
- **Hiding the price hides the way to order.** `fmp_summery_price()` renders
  the price and `woocommerce_template_single_add_to_cart()` inside one
  condition, so a store hiding the price gets a showcase entry. The app drops
  its add bar with it. The card's quick-add `+` stays, as on the website.
- **`summery` has no app surface.** The dish screen draws the full
  description where the website draws the excerpt; the excerpt appears only on
  a menu row, which `fmp_item_fields` governs. Published and carried so the
  gap looks deliberate rather than unnoticed.
- **`_ingredient_status` and `_nutrition_status` are not the per-dish
  switches they look like.** They are only ever written on the plugin's own
  post type, so on a WooCommerce product they are always absent. Reading them
  would have hidden every row task 2.7 let a store enter.

### Measured on the dev site
Six cases through the real payload, seeding `hide_options` and restoring it:
nothing hidden, four hidden, all eight hidden, a dish with no content, a
variation inheriting its parent's answer, and no product behind the payload
at all.

### No device pass
Same as 8.9: the iPhone points at the demo site, which runs the released
plugin, and the OnePlus is not attached. This one is more visible than most —
it changes what a dish screen draws — so it is worth a look before release.

### Five things worth not re-learning
In `FINDINGS.md`: the one-setting shape and the price/Add-button pairing; why
`_ingredient_status` must not be read, and the website bug on the other side
of it; `summery`'s missing surface; that `_Hero` holds the only way off the
screen, so hiding the image cannot drop it; and a setting whose own help text
promises an excerpt fallback that no code in either plugin implements.

## Task 8.9 — an app order's slot is judged when it is placed
Branch `fix/slot-validation`, PR #71. Plugin half in food-menu-pro#32.
**App + Pro**. 7 new tests, 920 in total.
**Phase 8 is complete again.**

### What landed
Pro gains `AppSlotGuard`, on
`woocommerce_store_api_checkout_update_order_from_request` at priority 5 —
the one hook on this path that is handed the request, and one that runs
**before payment**, so a refusal costs the customer nothing. It asks
`SlotsApi::validate_choice()`, which **rebuilds the list the app was given and
looks for the entry**. That is the whole design: a second implementation of
the rules would drift from the first, and the rules are the schedule, the
preorder window, closed days, past times, the slot's order cap, a timed dish's
hours and a dish's per-slot cap.

Refusals come back as a 409 with the plugin's own words. The app classifies
any `slot_*` code as a new `CheckoutFailureKind.slot`, forgets the chosen
time, re-reads the list and says so in the banner.

**Gated on `X-FMP-App`**, so the website's block checkout — which has the
identical hole — behaves exactly as before. Verified both ways on the dev
site: with the header a stale time is refused `409 slot_not_offered`, without
it the same order is accepted.

### Measured on the dev site
Every path exercised through the real plugin against real settings, seeding
and restoring as it went:

| Submitted | Result |
|---|---|
| a slot the list just offered | accepted |
| ASAP (empty time) | accepted |
| a time no window contains | `slot_not_offered` |
| no date | `slot_missing_date` |
| a date 30 days out, window 2 | `slot_after_last_date` |
| cart 2 of a dish capped at 1 | `slot_sold_out`, "Only 1 of … left for this slot." |
| an unparseable date | accepted, deliberately |
| a stale time, no `X-FMP-App` | accepted — the website is untouched |

### No device pass, and that is a gap
Only the iPhone is attached, and it points at the live demo site, which runs
the **released** plugin — so it cannot see this code at all. The OnePlus, the
one device that can reach the dev site, is not connected. The server half is
verified against the real plugin as above and the app half by widget tests;
what has not been watched is a customer reading the banner and picking again.
The sequence to run is in the PR.

### Four things worth not re-learning
In `FINDINGS.md`:

- **The ASAP row's value is the empty string.** The first draft refused an
  empty time before looking it up, which would have refused every ASAP order
  on every store. An empty time is not a missing one; the lookup decides.
- **A presence check for the Store API exists and is hooked to nothing.**
  `CheckoutPickupDelivery::validate_checkout_data()` is referenced once in the
  whole plugin — its own declaration. Part of why this gap read as covered.
- **`slot_` is matched before `cart_item`, on purpose.** A slot refusal names
  a dish and is not about the dish.
- **`is_enabled()` defaults dine-in to on and `PickupDelivery` does not.**
  Spotted, deliberately not fixed, and the dine-in-only open question will
  have to settle it.

## Audit — a second pass over both plugins, by hooks rather than features
Branch `docs/slot-validation-gap`. **Docs only.** No code, no new tests.

Run before starting task 10.1, to check what the app still misses. The first
two audits (Phase 8, Phase 9) walked the vendor's feature list and the settings
screens. This one diffed every `add_filter`/`add_action` on a WooCommerce hook
in either plugin against what the Store API actually fires.

### What it found
**One ordering defect, now task 8.9.** An app order's time slot is never
validated when it is placed. The website guards a slot three times; two of
those hooks are fired by `WC_Checkout` and by nothing else, and the third reads
`$_POST` and a cookie, which a JSON request from a token client does not carry.
The app's only protection is `SlotsApi` marking a slot full while it builds the
list — true at that moment and never again. **Phase 8 is reopened** for it.

**Three checkout texts, folded into task 10.2.** `fmp_checkout_terms_text`,
`fmp_checkout_heading_text` and `fmp_checkout_place_order_text`. The terms one
is the sharp case: the app already prints its own sentence in that exact spot,
so this is not a blank waiting to be filled.

**One question to settle before 10.2**, now an open dependency: on the website
every `fmp_checkout_show_*` toggle does nothing unless
`fmp_enable_custom_checkout` is on. The app has no such mode, so "respect the
toggles" needs a decision either way.

**One dead setting.** `allow_order_type_for` is rendered, described and saved,
and read by nothing in either plugin. The per-type `enable_pickup` /
`enable_delivery` pair is what works, and `/app/order-types` already reads it.

### What it cleared
Add-on min/max selection, the nine-field checkout extension contract,
`time_required`, `fmp_order_exclude_product_types`, `_fmp_is_new`,
`_fmp_slot_limit_exempt` and customer order cancellation — all either already
handled or not customer-facing. Listed in `FINDINGS.md` so they are not paid
for twice.

### The lesson, in `CONTEXT.md` and `PLAN.md`
A feature audit finds anything a store can *configure* and the app ignores.
It does not find a rule that has no setting of its own: slot validation is
three `add_action` calls and no field, which is how it survived two passes.
`CONTEXT.md` now carries the table of which WooCommerce hooks run for this app
and which are classic-only, because that is the fact both 8.6 and 8.9 turned
on.

## Task 9.4 — The customer can leave a tip
Branch `feat/tips`, PR #68. **App + Pro**. 16 new tests, 913 in total.
**Phase 9 is complete.**

### What landed
The cart payload gains a `tip` block — whether the store takes tips, which
kinds, where it asks, its own prompt, and what is currently on the cart — and
`POST cart/extensions` sets or clears it. The app draws the row on the
checkout **and the cart**, since a store can ask on either.

On the OnePlus: "Do you want to provide a tip?", an Amount/Percent toggle, a
$3.00 tip added, and the total moving **$26.77 → $29.77**.

### Four things worth not re-learning
In `FINDINGS.md`:

- **A tip is a fee, which is why it survives where 9.3's discount did not.**
  Fees are line items, so `$order->calculate_totals()` counts them. An order
  placed with a 15% tip came out carrying `Tip(15%) = 1.95`. The rule to keep:
  when the plugin reaches the cart through a *fee* the app needs nothing; when
  it reaches the cart through a *total filter* the order will not see it.
- **`cart/extensions` is the only door into the cart's session.** The session
  the app's cart uses is the one the `Cart-Token` names, and only Store API
  routes load it — a tip written from an `fmp/v1` route would land on a
  different session and never reach the cart.
- **Registering it has the `woocommerce_blocks_loaded` timing trap** the
  codebase already documents three times. Cost one round of "there is no such
  namespace registered".
- **Every `FilledButton` here is full width by theme**, because
  `Size.fromHeight` means infinite width. One cannot sit in a `Row` without a
  `SizedBox`, and the error names neither the button nor the theme.

### No preset amounts
The plugin configures none — the website renders a bare number input — so the
app offers none. Drawing "10% / 15% / 20%" would be inventing a store policy
and then charging a customer for it.

## Task 9.5 — The banners are the store's own promotion
Branch `feat/special-menu`, PR #67. **App + Pro**. 12 new tests, 897 in total.

### What landed
`GET /app/special-menu` publishes the plugin's Special Menu — title, offer,
duration, end date, button and chosen dishes — and the carousel draws one
banner per dish: the offer is the badge, the dish is the title, the store's
own words about when it runs are the line underneath, and **tapping opens the
dish**. That closes the tap-target question task 2.5 left open.

On the OnePlus: **20% OFF / Double Smash / Friday to Sunday only** over the
dish's photo, four dots for four dishes, and a tap lands on Double Smash.

### Three things worth not re-learning
In `FINDINGS.md`:

- **The schedule is the only switch.** `fmp_menu_popup_duration` is an end
  date and there is no enable flag beside it. The route answers one `active`
  boolean rather than the ingredients, because the question is three — an end
  date, today, and whether anything survived the branch filter.
- **Scoped to the branch, which the website's popup is not.** The chosen
  dishes are a settings array, not a query, so nothing filters them; on a
  multi-branch store that would be a banner leading to a dish the branch
  cannot make.
- **Drawn as the carousel, not the modal.** `fmp_menu_preset`,
  `fmp_menu_close_behavior` and the modal's colours are read by nothing here.
  They describe a modal this app does not have.

### Posts stay, as the lesser path
2.5's WordPress-post banners remain the fallback: a store may already have
published into that category, a post is still the only way to run a banner
that is not about one dish, and a store on an **older plugin** gets a 404 from
the new route — which must not cost it the carousel it already had.

## Task 9.3 — An app order charges what the customer agreed to
Branch `fix/order-discount`, PR #66. **App + Pro**, not `pro` as planned.
3 new tests, 885 in total.

### The plan had this backwards
9.3 was written as a missing explanation: the total drops and nothing says
why. The reverse is true. The fixed discount is applied to the cart and
**lost when the order is created** — the Store API calls
`$order->calculate_totals()` where the classic checkout copies
`WC()->cart->get_total( 'edit' )`.

Measured: cart quoted **$122.00**, order created at **$125.00**, and nothing
refused it. `expected_total` compares against the cart, which *was* correctly
discounted, so the guard that exists for exactly this had nothing to catch.
Cash on delivery then collects the larger figure.

So the planned fix — write a meta note — would have papered over an
overcharge by explaining a discount the customer never received.

### What landed
Pro carries the quoted total onto the order in
`woocommerce_store_api_checkout_update_order_from_request`, the one window
after `calculate_totals()` and before the route saves, and writes
`fmp_discount_off` so the website's own thank-you page and admin screen can
say why.

Verified against the dev store, same cart both ways:

| Request | Cart quoted | Order created at | Note |
|---|---|---|---|
| no `X-FMP-App` | $122.00 | **$125.00** | — |
| with `X-FMP-App` | $122.00 | **$122.00** | `After Discount off 3` |

### Three things worth not re-learning
In `FINDINGS.md`:

- **The website's block checkout has the identical bug** and deliberately
  keeps it. Only its classic checkout is correct; `CheckoutDiscount` is a
  frontend script that draws a message and touches no total. Fixing it for
  everyone would change what live stores charge on a plugin update.
- **`X-FMP-App` exists because the Store API is not the app's private road.**
  The website's block cart speaks it too, so "a Store API request" and "an app
  request" are different things. Unconditional and first in the chain, unlike
  the branch and order-type headers, which carry a choice that may not have
  been made yet. Every app-only plugin change after this one will need it.
- **The note is written to post meta *and* through CRUD.**
  `standard_message()` reads it with `get_post_meta()`, so that is where the
  display looks; CRUD is what is correct under HPOS, which this store has on.

### Not included
The app's own order screen still does not show the discount — `/app/orders/{id}`
does not publish `fmp_discount_off`. 9.3 was scoped to the order, the emails
and the admin, and that is what it did.

## Task 9.2 — The discount says so
Branch `feat/discount-badge`, PR #65. **App + Pro**. 10 new tests, 882 in
total.

### What landed
The discount block gains a `badge`: `scope`, the store's own `label`
("Discount 15%") and its compact `short` ("15% off"). The app draws the short
form in a card corner opposite the heart, beside the prices on a menu row, and
the full phrasing on the dish screen next to the struck pair.

On the OnePlus: *Loaded Fries* carries **15% off** over its photo and
**Discount 15%** beside `$5.95 $7.00` on its own screen.

### Where the store asked for it, and nowhere else
`fmp_discount_badge_display` is `product_page` or `everywhere`, and both of
the website's badge paths return early on anything else — so a third value
means **no badge anywhere on the website**, silently. The payload reports that
as `scope: none` rather than guessing, because the app has to agree with the
website rather than improve on it.

The dev store had exactly that problem: seeded with `all`, which looks right
and does nothing. Corrected to `everywhere` and recorded in `LOCAL_DEV.md`.

### Also fixed: the entity bug on the dish card
`DishCard` was the one surface drawing a dish name raw, so *Chef's* reached
the menu grid as `Chef&#8217;s`. Folded in rather than given its own task
because 9.2 was editing that widget anyway. One `plainText()` call, three
widget tests, and it now matches `DishRow`, `CartLineRow` and the detail
screen.

## Task 9.1 — The menu charges what the cart charges
Branch `feat/menu-discount`, PR #62. **App + Pro**. 6 new tests, 872 in total.

### What landed
The product payload's `food-menu-pro` extension gains a `discount` block —
`active`, `percentage`, `price` and `was`, the two amounts in minor units like
every other Store API price. The app folds that pair into
`ProductPrices.price` and `.regularPrice`, which makes the dish card, the menu
row and the detail screen draw the struck pair **without one widget being
touched**: all three already do that for a WooCommerce sale.

On the OnePlus: *Double Smash* reads **$11.82** over a struck **$13.90** on the
card, and adding it to the cart charges $11.82. Before this the card read
$13.90 and the cart charged $11.82, with nothing to explain the gap.

### The dev store had no discount configured
Exactly the hole task 8.5 found with shipping: the whole of Phase 9 was
unexercisable. 15% off the Burgers category is seeded and **kept**, recorded in
`LOCAL_DEV.md`. *Crispy Chicken Burger* is the useful case because it is also
on a WooCommerce sale, so the two mechanisms stack.

### Two things worth not re-learning
In `FINDINGS.md`:

- **Matched on the parent, priced from the item** — the rule can never match a
  variation, because a variation carries no `product_cat` terms. The cart
  already works this way; the payload copies it rather than inventing its own.
- **`was` is the sale price, not the regular price.** 11.25 → 9.75 → 8.29
  strikes 9.75. Striking 11.25 would claim a saving of 2.96 when the customer
  saves 1.46 against what they would otherwise have paid.

## Task 8.7 — The app refuses a store that is not a shop
Branch `fix/ordering-mode-gate`, PR #61. **App + Pro**. 7 new tests, 866 in total.
**Phase 8 is complete.**

### What landed
`AppApiFns::check_ordering()` refuses the nine ordering routes with
`fmp_ordering_disabled` when `fm_food_menu_type` is not `online_ordering` or
WooCommerce is inactive — the gate every other ordering controller in both
plugins already has. The account routes are untouched.

The app reads that refusal off the **order-types call it already makes at
launch** and draws an explanation where the menu would be, instead of
"Nothing on the menu here yet." — which blamed the restaurant for having no
food rather than saying it does not sell online.

Verified on the OnePlus with the dev store flipped to `food_menu_post` and
back: the panel replaces the whole menu, and everything returns when the
setting is restored.

### The default is the showcase, which is the point
`?? 'food_menu_post'`. This was not an exotic misconfiguration — it was every
store that had installed the plugin and not yet opened the settings screen.
The app would have offered all of them a cart.

### Three things worth not re-learning
In `FINDINGS.md` with the evidence:

- **The Store API checkout is deliberately left open.** It is WooCommerce's
  own route, the one the website's block checkout posts to, and a showcase
  store may still sell through WooCommerce's own pages. Refusing it would
  break those sites. The app's routes refuse; that is far enough.
- **The cart bar sat on top of the explanation offering $13.00.** Found on the
  device. A real showcase store never fills a cart, but one that *switches*
  into showcase mode leaves its customers holding them. The Cart tab stays
  reachable on purpose; only the bar that leads towards checkout goes.
- **Watching a network-backed provider from a widget cost three test files.**
  `CartBar` had no such dependency before, and the failure reads "A Timer is
  still pending even after the widget tree was disposed", which names the
  timeout rather than the cause.

## Task 8.6 — A pickup order is no longer charged for delivery
Branch `fix/pickup-shipping`, PR #60. **App + Pro**, not app-only as planned. 7 new
tests, 859 in total.

### What landed
`X-FMP-Order-Type`. Pro's new `AppOrderTypeScope` reads it on Store API routes
and answers `woocommerce_cart_needs_shipping` false for a pickup cart, which
zeroes the shipping total and keeps the rate off the order. The app sends it on
all five cart routes and on checkout, and **re-reads the cart when the type
changes**, so the total moves on the tap rather than at the next thing that
happens to touch the cart.

Verified on the OnePlus against the dev store: $13.00 of food, Delivery
**$17.95**, Pickup **$13.00**, switching live in both directions, with the
plugin logging `order-type=pickup` / `order-type=delivery` on the cart request
each tap caused.

### The plan's fix would not have worked
8.6 said to stop sending `shipping_address` on a pickup order. That changes
nothing: the fee is on the **cart**, not in the checkout body, and WooCommerce
prices shipping from the customer's profile anyway — an order sent a
deliberately empty shipping address came back carrying the profile's. The cart
had to be told instead, which is a plugin change, which is why this is `app +
pro`.

### Three things worth not re-learning
Each is in `FINDINGS.md` with the evidence:

- **The website has the same bug** — no order-type-aware shipping logic exists
  anywhere in either plugin. Deliberately not fixed, because a filter that
  applied to web requests would change every existing store's pickup totals on
  an update. The header is app-only; the website is untouched.
- **An interceptor was the wrong shape.** The first attempt read the order type
  from a provider that is itself an HTTP call through that same interceptor:
  compile-time `top_level_cycle`, then a runtime deadlock with zero requests
  leaving the app. And even working it would have been invisible, because an
  interceptor changes the next request without causing one. The fee is in the
  *response*, so the **cart** needs the dependency, not the transport.
- **It degrades safely.** On a store running the released Pro — the live demo
  site — the header is ignored, `needs_shipping` stays true and the pickup fee
  remains. Today's behaviour, not a failure.

### What was deliberately not done
The task's own heading, "a pickup order sends a delivery address", is left as
it is. The address comes from the customer's WooCommerce profile rather than
the checkout body, so the app cannot withhold it, and the website records one
on a pickup order too. The charge was the bug.

## Vendor feature list — coverage walk
Branch `docs/vendor-feature-coverage`, PR #59. **Docs only**, no code and no plugin
change. Not a numbered task, like the review in PR #51 it extends.

### What landed
All **39 sections** of `FEATURES-FROM-DEVELOPER.md` — 15 free, 24 Pro — walked
against `PLAN.md` and `PROGRESS.md` and written up as two tables in
`FINDINGS.md`, one row per section with a verdict and the owning task. PR #51
established that the list is *accurate*; this establishes that the plan
*covers* it, so "checked line by line" can be audited instead of taken on
trust.

### Nothing new is missing from the ordering path
Which is the main result. Phase 8 found the orders the website can take and the
app cannot, and a second pass over the vendor's own inventory found no more.
Four sections needed the plugin code read rather than the docs, and all four
came back clean:

- **Add-ons do reach an app order's emails and slips** (Pro §3.7).
  `AppCartAddons` writes the website's own `fmp_addons` cart shape, so
  `FrontendCartAction::display_checkout_order_line_item` fires on a Store API
  order too. Only `_fmp_addon_selection` from 7.4 stays hidden, by design.
- **Currency formatting is honoured** (Free §13). The plugin's own currency
  settings are dead in the mode the app needs — `trailing_zeroes` is guarded
  by `! has_pro()` and `getCurrency()` only labels admin fields — so
  WooCommerce's settings are the real ones, and the Store API publishes them.
- **HPOS is safe** (Free §15.4). The `fmp/v1/app` routes use WC CRUD; their
  only `get_post_meta` calls are on products, which are still posts.
- **"Blocks support" is load-bearing, not irrelevant** (Free §7.3). The Store
  API *is* the Blocks API, which is also why 8.2's required-field behaviour
  matches the block checkout rather than the classic one.

### Three gaps, all presentation
Recorded as open dependencies in `PLAN.md`, not as tasks, because each is a
decision first: the app reads **none** of the store's presentation settings
(`primary_color`, `company_logo`, two detail-page colours, the checkout heading
and button text); it has **no localization layer** while the server half
already answers in the site's language, so a translated store gets a
half-translated app; and a custom status's **icon** is never published or drawn
while its colour is.

None blocks an order, which is why Phase 8 missed all three — it was looking
for orders the app cannot take, and these are orders it takes and then draws
in its own clothes.


## Task 8.5 — Choosing how it is delivered
Branch `feat/shipping-rates`, PR #58. **App-only**, no plugin change. 7 new tests, 852
in total.

### What landed
The cart's own `shipping_rates`, drawn as a radio list on the checkout and
chosen with `POST cart/select-shipping-rate`. Until now the app rendered
`total_shipping` once the server had decided for it, which is only right for a
store running exactly one method; a store with zones or two methods was
offering a choice the customer never saw.

### The dev store had no shipping at all
No zone, no method, so every cart answered `shipping_rates: []` and none of
this could be exercised — which is why it stayed unbuilt this long. A
"Delaware" zone now carries two flat rates, $4.95 standard and $9.95 express,
and `cart_with_shipping.json` is captured from it. Kept, and recorded in
`LOCAL_DEV.md`: **it changes delivery totals**, which is what a real store
looks like.

### What is drawn, and what is not
- **One rate is reported, not offered** — price shown, no radio. A control
  that cannot change reads as a broken one.
- **Pickup draws nothing**, and neither does an address no zone covers. An
  empty list is not a choice withheld; it is a store that cannot deliver
  there, which belongs to the address block.
- `method_id` is never branched on. A store can install a method this app has
  never heard of, and its name and price are all the app needs.

### The device found the radio
The selected row was the only one drawn **without** a radio, because the row
inferred "show one" from being tappable and the chosen row is not. It read as
the odd one out rather than the chosen one. Rows in a list of alternatives now
always carry one, and say so through `Semantics` as well, which is what the
test asserts.

### Verified on the Android device, against the dev site
Standard preselected at $4.95 with the total at $17.95; tapping Express moved
the Delivery row to $9.95 and the total to $22.95, from the server's own
recalculated cart.

### And it reproduced task 8.6
With a rate selected, switching to **Pickup** leaves the $9.95 on the total —
an order the customer collects, charged for delivery. The section disappears
and the fee does not. Written up in `FINDINGS.md`; the fix is 8.6's.

## Task 8.4 — Choosing a date
Branch `feat/date-strip`, PR #57. **App-only**, no plugin change. 12 new tests, 845 in
total.

### What landed
A row of date chips above the slot list, one per date the store takes orders
for, labelled "Today", "Tomorrow", then "Fri 13 Nov". Picking one reloads the
slot list for that day. The fields were already arriving on `/app/slots` and
had been unused since task 5.3.

### Null `last_date` means today only
It is sent **only** when `fmp_preorder_max_days` is above zero, so a store
that has never switched pre-ordering on sends null and gets exactly one date
— which is what its own website offers. Reading null as "no limit" would have
drawn a strip of dates no store had agreed to take orders on.

The route itself does not enforce the bound it publishes: with no `last_date`
its date check passes anything. Left alone, for the same reason task 8.2 left
required checkout fields unvalidated — tightening it changes the website too.
Recorded in `FINDINGS.md` as an open dependency.

### The chosen time cannot survive a date change
Slot identity is minutes within a day, so 6:30 pm on Thursday and 6:30 pm on
Friday are the same number. Moving dates clears it and the list falls back to
the earliest open slot on the new day, rather than silently carrying a choice
to a day where that time may be full or closed.

### Found by placing the order
The order-received screen said "Delivery / 12:00 am" and **not which day**.
Until this task every order was for the earliest date, so a bare time was
unambiguous; the first pre-order made it a lie. `scheduledDate` now appears on
the tile and beside the estimate, and stays empty for an ASAP order, which has
no day to be wrong about.

A closed day inside the range is still offered, and answers with the store's
own "we are closed" message. The app cannot know a store's weekly closures
without asking for that date, and a chip that explains itself beats one
silently missing.

### Verified on the Android device, against the dev site
`fmp_preorder_max_days` set to 4: the strip drew Today through Sat 14 Nov,
picking Fri 13 Nov reloaded the slots to that day's own windows — no ASAP,
since ASAP is a today-only idea — and order **#73** stored
`fmp_delivery_date = "November 13, 2026"` with `fmp_delivery_time = "12:00 am"`.

### Dev-site state
`fmp_preorder_max_days` was **restored to unset**, diffed byte-identical
against a backup. Order #73 is kept, as the other app-placed orders are.

## Task 8.3 — Timed dishes
Branch `feat/timed-dishes`, PR #56, with the plugin half on `mobile-app`
(food-menu-pro#30). 9 new tests,
833 in total.

### What landed
A `timed` block on the Store API product payload — `available`, `behavior`,
`note` — and the treatment the store asked for in the menu. A breakfast dish
at nine at night now reads "Will be Available: 8:00 am – 11:00 am" in the
store's own words, with the photo dimmed and the add button dead, or it is
gone from the menu entirely, per `fmp_timed_products_behavior`.

### Asked, not reimplemented
`available` comes from the same resolver `woocommerce_is_purchasable` uses,
and `note` from `get_schedule_text_for_product()`, which is what paints the
website's own badge. The app cannot word it differently from the web page,
and no schedule arithmetic was written in Dart. The new
`TimedProducts::app_availability()` is a reader over both.

### One line in the model did most of the work
`Product.isOrderable` folds the clock in beside stock, so the add bar, the
stepper, the quick-add `+` and `canAddDirectly` all came right without being
touched — every screen that already respected a sold-out dish now respects
the clock. `unavailableReason` picks the words, **stock first**: a dish that
is both sold out and out of hours is sold out.

### What the app decides, and what it does not
`behavior` is reported, not applied. Hiding happens in `MenuRepository`,
because the plugin's rules are not a taxonomy the Store API can filter on —
**so a page of twenty can arrive as nineteen**. The alternative was a dish
the store asked not to show.

A hidden dish still *draws* if something reaches it directly, a favourite or
a link, saying why rather than being a dead end.

### A warning that was being printed into the JSON
`find_matched_rule_for_product()` passed a `$moment` it has no parameter for.
PHP 8 warns and passes null, which is the "now" the method wants, so the
behaviour was accidentally right — but with `display_errors` on, the warning
landed in the middle of the Store API's response and the app could not parse
a single product. **This touches a website path**, minimally: the call now
uses the default, which is what PHP was already doing.

### Verified on the Android device, against the dev site
Both treatments, with two rules seeded: Margherita greyed out and refusing
with "Will be Available: 2:00 am – 4:00 am" on the row, the detail badge and
a dead add bar; then the same dish gone from search entirely once the store
was switched to `disappear`.

### Dev-site state
The behaviour setting was switched to `disappear` and **restored**, diffed
byte-identical against a backup. Of the two seeded rules, one is **kept**:
"Off the menu late", hiding Mushroom Risotto between 11:00 pm and 11:59 pm.
It blocks nothing during working hours and leaves the feature exercisable.

## Task 8.8 — What the first device pass found
Branch `fix/device-sweep`, PR #55, with the plugin half on `mobile-app`
(food-menu-pro#29). 3 new tests,
824 in total. **The backlog task**: 7.2, 7.3, 7.4, 8.1 and 8.2 had all shipped
without a device pass because the OnePlus was locked, and the phone came back.

### The sweep itself
Signed in on the device, ordered a variable dish with the store's three
checkout questions answered, placed order #72, tracked it, walked the history
both tabs, and reordered from a past row. Everything those five tasks claimed
is true — including `_fmp_custom_fields` arriving as
`{"custom_0":"Flat 3B","custom_1":"A friend","custom_2":["Nuts","Gluten"]}`,
under the key the admin metabox, kitchen monitor and emails read.

Then six defects, none of which the suite could have caught.

### The two that broke a feature outright
**A variable-dish order could never be reordered.** `AppCartAddons` skips
add-ons on a variable product on purpose, so nothing is ever recorded for one
— and `AppReorderApi::line()` asked the *parent* whether the dish takes
choices, found the dev store's global group, and refused. Order #72 was
refused by the app that had just placed it.

**The app asked a question the cart threw away.** `/app/products/{id}/addons`
published the Cutlery group for Build Your Pizza, which the website would
never render and the cart would never apply. Both now follow the same rule as
the cart.

### The three that looked broken
The order screen printed `_addons_price` and the raw `_fmp_addon_selection`
JSON at the customer, and `&#036;2.50` where a price belonged:
`get_formatted_meta_data( '', true )` overrides the `_` hide-prefix that makes
underscore meta private. **Calling it with no arguments fixed the duplicated
size too** — it drops an attribute already spelled out in a variation's name,
which is what printed `Medium` under "Build Your Pizza – Medium". Entities
needed `html_entity_decode`; `wp_specialchars_decode` knows five named ones
and this is numeric.

The dish header kept reading "from $8.50 to $15.00" over a button charging
$11.50, because only the add bar followed the resolved variation.

### The one that reverses an earlier decision
7.3 drew each stage's time on the **restaurant's** clock, server-formatted.
The dev store keeps its books in UTC, as most WordPress sites do, so the
screen showed `Today, 2:52 PM` in its header above `November 11, 2026 at
8:52 am` in its timeline. The app now re-zones `at_utc` like every other date
and keeps `at` as the fallback. See `FINDINGS.md` for why that beats the
original reasoning.

### Verified on the Android device, against the dev site
Each fix re-walked after the rebuild: no add-on group on the pizza, header
and button both $11.50, the lemonade line reading
`Medium 12" ($2.50) · Mushrooms ($0.75) · Basil · Extra napkins please`,
timeline and header agreeing on `Today, 12:29 PM`, and order #72 reordering
into a cart line that says Medium.

### Dev-site state
Order **#72 is new and kept**, set to `completed` to reach the footer reorder
path. It is the reproduction for the variable-dish reorder refusal and it
populates the Past tab. Nothing else changed.

## Task 8.2 — Order Extra Fields
Branch `feat/checkout-fields`, PR #54, with the plugin half on `mobile-app`
(food-menu-pro#28). 17 new tests, 822 in total.

**Still not run on a device.** Fifth task running.

### What landed
`GET /app/checkout-fields` publishes the store's own checkout questions, and
the checkout draws them under "Additional information": a text input or a
select, required ones marked and validated, multi-selects as checkboxes.
`OrderDraft` posts them under `fmp_custom_fields` instead of the empty map it
has sent since task 6.2.

### The key is the position
The website writes each answer under `custom_{index}` and reads it back by
pairing that key with the definition at the same index — nothing stores the
label with the answer. So the key is **published rather than derived**, and
reordering the fields in settings re-keys every past answer. That is the
website's behaviour and no route can fix it; it is now written down.

Unusable definitions are dropped **after** their index is taken, so removing
one does not shift the keys of the rest.

### What was deliberately not done
**No server-side validation.** The classic checkout enforces required fields;
the **block** checkout does not — it renders the asterisk and never blocks the
order, and the Store API saves whatever arrives. Adding the check would fix
both and **change the website**, which the app-only rule forbids without a
decision. Raised as an open dependency.

So the app validates in its own `Form` pass and a crafted request can still
skip a required answer — exactly as it can on the website today.

### Verified
Five definitions seeded on the dev site, two deliberately unusable: three come
back keyed `custom_0`–`custom_2`, with the multi-select's comma-separated
options split and its `multiple` flag resolved from the string `"true"` the
React settings form stores. An order placed through the Store API with all
three answered stored
`{"custom_0":"Flat 3B, buzzer 12","custom_1":"Instagram","custom_2":["Nuts","Gluten"]}`,
which pairs back to the right labels. The throwaway order was deleted; the
definitions are kept and documented.

## Task 8.1 — Variable dishes
Branch `feat/variations`, PR #53. 20 new tests, 805 in total. **App-only, no
plugin change** — but it needed the dev site's demo data fixed first.

**Still not run on a device.** The OnePlus is locked and in airplane mode, as
for 7.2, 7.3 and 7.4.

### What landed
An attribute picker on the dish screen, drawn like an add-on group because to
a customer "Size: small, medium, large" and "Choose your size" are the same
question. The chosen variation is read back as a product of its own for its
price and its stock, `variation` goes out on add-to-cart, and the cart line
says which size it is.

### The demo data was the first bug
`Build Your Pizza`'s three sizes had **empty** attribute values, which
WooCommerce reads as "any" — three variations matching every size, at three
different prices. Through the Store API that was `value: null` everywhere,
which looked at first like an API limitation for custom attributes. It was
not. The attribute was also named `pa_size`, which is what a customer would
have read on the website. Both fixed, and `LOCAL_DEV.md` records it.

The app still treats an empty value as a **wildcard**, because a store may
genuinely use one — "Large, any crust" is a real variation.

### Reading the live payload settled the design
No prices on `variations[]`, and `include=` does not return variations, so
they cannot be batched. But `GET /products/{variation_id}` works and carries
the variation's own price **and stock** — a size can be sold out while the
dish is not. So the chosen variation is fetched on demand and cached per id;
flipping back to a size already seen costs nothing.

Matching is on `name` and `slug`, never ids: a custom attribute comes back
with `id: 0` on the attribute and every term.

### Three things found on the way
- **The cart line would have shown nothing.** `item_data` is empty for a
  variable line; the size is only in the item's `variation` key. Two sizes of
  one dish were about to be two identical rows.
- **`_addedLine` matched the parent id**, and a variable line comes back under
  the variation's. Harmless today — the only caller ignores the result — so it
  was closed rather than left as a trap.
- **An unresolvable combination is named**, not posted. Every attribute
  answered and still no match means the store never made it, and saying so
  beats letting the server answer "no such variation", which reads as a fault.

### The fixtures were stale again
`product_variable.json` carried the broken `value: null` data, so a test could
not have caught any of this. Re-captured, along with a new
`product_variation.json` for the Medium pizza.

## Task 7.4 — Reorder
Branch `feat/reorder`, PR #52, with the plugin half on `mobile-app`
(food-menu-pro#27). 15 new tests, 785 in total. **Phase 7 is done.**

**Still not run on a device** — the OnePlus is locked and in airplane mode, as
it was for 7.2 and 7.3. Three tasks now. The route was exercised end to end
against the dev site; the screens are covered by the suite.

### What landed
Reorder on past history rows, beside "Details", and as the primary action in
the order footer. The plugin grew `GET /app/orders/{id}/reorder` and the line
meta behind it.

### The data was already there
The hard part turned out not to exist. By the time the add-to-cart filter
runs, the app has already sent exactly what a reorder needs — the payload
`cart/add-item` accepts. It was being used to build the website's cart rows
and then discarded. So the selection is now kept beside those rows, copied to
the order line, and handed back unchanged. The stored payload and the request
body are the same thing, so the round trip cannot drift. See `FINDINGS.md`.

### What the route deliberately does not do
It adds nothing to a cart. The app re-submits each line through the Store
API's own `cart/add-item`, where add-on validation, branch scoping, timed
products and stock already work — a dish sold out since, or a group that has
become required, fails exactly as it would on a first order. Rebuilding the
cart inside the plugin would have meant reproducing all four.

### Old orders, and the case that is not a refusal
A line with no recorded selection is refused — **unless the dish takes no
choices today**, in which case there was nothing to lose and it reorders fine.
On the dev site every dish matches a global add-on group, so every pre-7.4
order refuses there; on a store without global add-ons most would not.

### What the customer is told
The outcome is a toast, as the design has it. A failed *read* throws and the
cart is untouched, so the screen just says so. A line that fails to *add* is
named instead — "1 item added. 1 could not be." — because by then part of the
order is in the cart and a success message would be a lie. Nothing added at
all keeps the customer where they are rather than sending them to an unchanged
cart to work it out.

### Verified
A fresh order with a radio, two checkboxes and a textarea returns the
selection byte for byte, and posting that answer straight back to
`cart/add-item` rebuilds the line with `Medium 12"`, `Mushrooms`, `Basil` and
"Extra napkins please" intact. The same order's other line, added to the cart
before this code existed, correctly comes back `choices_not_recorded` — the
mixed case the app has to draw. Order 70 is kept on the dev site as the
fixture for it.

## Task 7.3 — Live order tracking
Branch `feat/order-tracking`, PR #50, with the plugin half on `mobile-app`
(food-menu-pro#26). 23 new tests, 770 in total.

**Not yet run on a device** — the OnePlus is locked and in airplane mode, and
the simulator cannot be signed in from a terminal. The endpoint was exercised
directly against the dev site; the screens are covered by the suite. This is
the second task in a row without a device pass, 7.2 being the first.

### What landed
The design's order screen is now whole: an estimate card, the progress strip
and the status timeline, plus the "Track order" button on order received that
had nothing to open.

The plugin grew `GET /app/orders/{id}/tracking` and a `progress` pair on the
history row's summary.

### The premise turned out to be wrong
`PLAN.md` had 7.3 as app-only work against the public `/track/{token}`,
drawing "a step out of four that only tracking knows". Neither half held:

- **The public route knows no such thing.** It answers the entries that
  happened, every one `completed`, because the website draws a history. There
  is no stage model anywhere in either plugin — see `FINDINGS.md`.
- **The estimate card never needed one.** It is the order's own `eta` and
  type, already on `/app/orders/{id}`. 7.2 withheld it for a reason that did
  not hold.

So the strip became a plugin question, and was agreed before building: Pro
publishes the stages, **for the app only**, leaving the website's route and
page untouched. The sequence is the store's own — the Order Statuses screen
drag-sorts its custom statuses and the presets ship as pipelines — so the app
still never reads a stage out of a slug.

### What the public route could not have done anyway
It expires. `fmp_tracking_link_expiry_days` closes a link that was emailed to
whoever placed the order and answers 410 after it, which is right for a shared
link and wrong for the customer's own order in their own signed-in app. The
app route is bearer-authed against the order's customer instead, and the
expiry does not apply.

### Found while building
- **A completed order read "2 of 6".** The stage builder stopped appending the
  future for a cancelled order and not for a finished one, so the declared
  pipeline was tacked on after completion. Caught by the history row, which
  draws a strip from the same numbers.
- **The estimate was about to appear twice**, once in the new card and once in
  the details list where 7.2 put it. It now sits in the card while the order
  is active and in the list once it is over, where it reads as a record of the
  slot chosen rather than a promise.
- **The captured order fixtures had gone stale**, missing `status_color` and
  `is_active` since 7.2 added them — and `is_active` defaulting to false
  silently withheld the estimate card. Diffed against the live route and
  fixed.
- **`canTrack` was removed.** It gated tracking on the tracking token, which
  the app no longer uses, so it would have withheld the button from orders
  that track perfectly well. The token stays as data.

### What 7.4 inherits
Nothing from here. Reorder still needs the plugin to record a re-submittable
add-on selection at checkout.

## Task 7.2 — The order history and order detail screens
Branch `feat/order-screens`, PR #48, with a two-field plugin addition on
`mobile-app` (food-menu-pro#25). 47 new tests, 747 in total.

**Not yet run on the device** — the OnePlus locked mid-task and needs a PIN.
Everything below is from the test suite and the fixtures captured off the dev
site, not from the phone.

### What landed
`OrdersScreen` replaces the Phase 7 placeholder: the design's two tabs over a
paged list, each tab its own query so its count is the server's. `OrderRow`
is the design's card — number, date, type, status pill, thumbnails, item
count, total — and `OrderDetailScreen` is the order in full.

The plugin grew `status_color` and `is_active` on the **single-order** payload
as well, since the detail header draws the same pill the row does and had no
colour for it.

### The status pill cannot be a lookup table
The design hard-codes a background and foreground per status, for the five it
knows. That cannot hold: the plugin lets a store invent statuses, so the app
would have no pair for "Out for delivery" at one shop and "In the oven" at
the next. The server sends **one colour per status** — its own, honouring
admin overrides — and the pill derives the pair from it, falling back to the
muted chip when there is none.

`parseHexColor` takes six digits only. CSS's eight-digit form is `#rrggbbaa`
and `Color(int)` reads `0xaarrggbb`, so accepting it would paint the status
in the wrong colour, confidently. Refusing is better than guessing.

### Three things deliberately absent
- **The timeline and the estimate card**, which are drawn from a step out of
  four that only the tracking route knows. Task 7.3.
- **The progress strip** on an active row, for the same reason. The row shows
  the status and the estimate, which it does have.
- **Reorder** — see below.

None is a stand-in saying "not built yet". Task 4.7 existed to clean one of
those up, and a test now asserts neither button is pretended at.

### Reorder turned out to be its own task
An order line records its add-ons as **display text** — `[Make it a meal] =
No thanks` — with no group id and no option id. Nothing can rebuild a
selection from that faithfully; matching labels back to the current groups
breaks the moment a store renames an option, and picks the wrong thing
silently.

WooCommerce's own `order_again` is no help either: it rebuilds a cart through
`woocommerce_order_again_cart_item_data`, and **neither plugin hooks it**, so
it would drop every choice too.

So a faithful reorder needs the plugin to store a re-submittable selection on
the line at checkout, and that only helps orders placed afterwards. Raised as
task 7.4 rather than shipped as a button that quietly loses what the customer
chose.

### Signed out is an invitation, not a 401
The first version asked for the history regardless, so a signed-out Orders tab
showed "You must be signed in to do that." over a "Try again" that could never
work. It now follows the wishlist: `isSignedInProvider` is watched in the
controller, so signing in loads the list and signing out drops it with no
invalidation anywhere, and the screen offers a sign-in instead of an error.

### Paging is tested at the controller, not the screen
A list with another page to come keeps a spinner in the tree, and
`pumpAndSettle` can never settle on one. The first attempt worked around it
with a page size of two, which also created a state that cannot occur —
`hasMore` means ten order cards are loaded, which always overflows a phone.
Paging moved to `ProviderContainer` tests; the widget tests keep to one page.

### Also new
`core/util/relative_date.dart`, because the app had no date formatting at all
and `intl` is not a dependency. "Today, 2:02 PM" / "Yesterday" / "12 Mar" /
"12 Mar 2025", always in the device's time zone — the server sends an offset,
and an order placed at 2pm must not read as 8am because the store keeps its
books in UTC.

## Task 7.1 — The order history endpoint
Plugin only, on `mobile-app` (food-menu-pro#24). No Flutter change — 700
tests, unchanged. The screens are task 7.2.

### What landed
`GET /app/orders`, paged as a bare array with `X-WP-Total` and
`X-WP-TotalPages`, which is the contract the app's pager already speaks for
the menu list.

A **summary** per order rather than the whole thing. The design's row shows
the number, the date, the order type, the status, a few dish thumbnails, a
count and the total — not the address, the customer, or each line's add-ons.
`row_items()` exists rather than slicing `items()` for the same reason: a row
draws no line totals and no add-on meta, and the first version sent both.

### The split is defined by what is *finished*
The design has Active and Past tabs. Listing the active statuses would have
been the obvious way and would have been wrong: this plugin lets a store
invent its own, so a custom "Out for delivery" would silently fall out of
both tabs. Naming the **endings** instead means anything new is active until
someone says otherwise, which is the safe direction.

`fmp_app_finished_order_statuses` covers the store whose custom status *is*
an ending. The default list is the one `OrderTracking::should_flag_as_new()`
already uses for the staff badge.

`checkout-draft` is in neither group — it is the half-finished order the
block checkout parks while the customer is still typing.

### `ltrim` does not strip prefixes
`ltrim( $slug, 'wc-' )` strips any of the *characters* `w`, `c`, `-`, so
`completed` comes back as `ompleted` and matches nothing. The filter handling
had exactly that bug before it ran. `str_starts_with` now. Grepped both
plugins: no other instance.

### Verified on the dev site
`any`/`active`/`past` → 6/4/2 with matching `X-WP-Total`; `per_page=4&page=2`
returns the last two; `per_page=5000` capped to 50; `group=wat` a 400 from the
enum; no token a 401; a **guest** order on the same site absent, since the
query is scoped by `customer_id`. `row_items()` proven to cap at four against
a six-line order. A custom status registered at runtime landed in **active**
with no configuration, and the filter moved `delivered` to past only once the
store actually registered it.

Two test orders were given `completed` and `cancelled` so the Past tab is not
empty for 7.2 — recorded in `LOCAL_DEV.md` rather than changed silently.

## Task 6.6 — A cart that outlives its branch
Branch `feat/branch-cart`, PR #46, with the plugin half on `mobile-app`
(food-menu-pro#23). 17 new tests, 700 in total. **Phase 6 is done.**

### The decision
Three options were on the table — warn, drop silently as the website does, or
let checkout refuse. **Warn at the switch, then drop**, with a server-side
refusal as the backstop.

The research is what settled it. The website's silent-drop looked like the
consistent choice until it turned out that pass
(`FoodLocation::validateCartLocation()`) is registered **only when the
`fmp_location_id` cookie is set** — and the app sends its branch as a header.
It had never run for a mobile client, and nothing else refused such a cart
either: the order was stamped with the new branch and accepted, so a kitchen
could receive an order for a dish it does not make.

So the server guard was not optional whichever option won, and once the app
has to ask the server anyway, asking *before* the switch costs one request
and turns a surprise into a choice.

### What landed
`BranchSwitcher` checks, asks, then drops and switches — in that order, so the
removals go out while the old branch is still in force. The dialog **names**
the dishes rather than counting them: whether to go ahead depends entirely on
*which* dish, and the customer should not have to back out and open the cart
to find out.

Both halves fail open. A failed check switches anyway; a failed removal
switches anyway. Stranding someone on a branch they are trying to leave is
worse than carrying a line, and the server refuses the order regardless.

### One hook, two behaviours
`AppBranchScope::unserved()` is the per-product form of the rule
`scope_query()` already expressed as a `tax_query` — including "a dish filed
under no branch is sold everywhere" — with variations resolved to the parent,
since the taxonomy is registered for `product` and never for
`product_variation`.

It hangs off `woocommerce_store_api_cart_errors`, which turned out to do both
jobs at once: on checkout the error becomes a **409**, and behind
`get_cart_errors()` the identical error lands in the cart response's `errors`
array, which the cart screen already renders. No second implementation.

The app needed no new failure classification — `CheckoutFailure` matches the
substring `cart_item`, so `fmp_cart_item_branch` already lands on the cart
kind with no retry offered. That is a coincidence of naming, so a test now
pins it.

### The bug the tests found
`check` first **sampled** the cart — `ref.read(provider).value` — and read
null as "nothing to lose". Right only once something else has loaded the cart,
and the likeliest moment to open the branch picker is a cold start where
nothing has. The dialog would not appear and the dish would go unmentioned,
which is the one thing this task exists to prevent.

A widget test caught it, because a harness has no cart bar quietly loading
the cart the way the real shell does — the same reason it would have survived
testing by hand.

### Verified on the device
On the OnePlus, against two seeded branches. Downtown chosen explicitly
dropped the menu from 18 dishes to 17 (Build Your Pizza is Uptown-only).
Garlic Bread added, cart 5 / $20.30. Switching to Uptown raised "Switch to
Uptown? … • Garlic Bread". **Cancel** left the branch, the dish and the sheet
alone. **Switch and remove** took the cart to 4 / $15.80 — exactly Garlic
Bread's $4.50 — put Uptown in the header, and brought Build Your Pizza into
the grid.

Also probed directly: the variation case (a cart line carrying variation 28
is judged by parent 27), branch 0 and a deleted branch both answering "serves
everything", the 409 at checkout, and an order at a branch that *does* serve
the dish still going through and still stamped `Downtown` / `53`.

The dev site was seeded and restored: the settings option diffs clean, both
terms are gone, all 18 products are visible again, and the throwaway scripts
are deleted.

## Task 4.7 — The quick-add `+`
Branch `feat/quick-add`, PR #45, with the plugin half on `mobile-app`
(food-menu-pro#22). 28 new tests, 683 in total. Phase 4 is done.

### What landed
`QuickAddButton` replaces the private `_AddButton` in **both** `DishCard` and
`DishRow` — one widget, so the landing grid and the menu list cannot answer a
`+` differently again. It adds the dish, spins while the request is in flight,
and opens the dish screen for anything that needs choosing first.

`QuickAddController` holds the product ids with an add in flight. State rather
than a flag on the button, because a menu list rebuilds on every cart change,
which is precisely while an add is running — a local flag would be thrown away
mid-request. A second tap is dropped, not queued.

### The task was not the one-liner it looked like
`Product.canAddDirectly` was `isPurchasable && isInStock && !hasOptions`, with
a comment claiming `has_options` covered both variations and required add-on
groups. It does not: `has_options` is WooCommerce's, and Food Menu's add-ons
never enter into it. The seeded **Fresh Lemonade** is a *simple* dish with a
required "Choose your size" group — `has_options: false` — so the `+` would
have fired an add the server refuses with `fmp_app_addon_required`.

Nothing had caught it because until this task the `+` did not add anything.

So Pro now publishes **`requires_choices`** on its Store API product
extension, and the app reads `needsChoices = hasOptions || requiresChoices`.
`has_options` was left alone on purpose: filtering
`woocommerce_product_has_options` would have fixed the app for free and
changed how every shop loop on the **website** draws its add-to-cart button
along the way.

The row's "options" label now follows `needsChoices` too, so a dish that leads
to choices says so whichever kind of choice it is.

### A second extension with the same namespace deletes the first
`requires_choices` could not be registered in a class of its own.
`ExtendSchema::register_endpoint_data()` stores callbacks at
`$extend_data[ endpoint ][ namespace ]` by plain assignment, so a second
`food-menu-pro` registration against the product schema would have *replaced*
the one publishing `ingredients` and `nutrition` — silently, with two fields
simply gone. `ProductFoodDataStoreApi` is therefore now
`Api/App/AppProductStoreApi`, which owns the whole block.

The required-ness rule moved to `AppAddonGroups::requires_choice()`, called
both by the validator that enforces it and by the field that advertises it.
They had to agree, and "required" turned out to include a group with
`min_selection > 0` that is not marked required at all.

### The snackbar that hid the thing it was confirming
A successful add first said "Iced Latte added". On the device that snackbar
landed **on top of the floating cart bar** — both are pinned to the bottom of
the shell's `Scaffold` — cutting "4 · View cart · $15.80" in half for two
seconds to say the same thing in words.

A success is now silent. The cart bar appears on the same frame and is the
design's own confirmation. Refusals keep their snackbar, and an add-on
refusal — which only a store on an older plugin can still produce — opens the
dish screen rather than leaving the customer told to choose something on a
screen with nothing to choose from.

### Verified on the device
On the OnePlus against the dev site. Iced Latte added from both the grid card
and the list row, cart 1 → 2 → 3 → 4 with the totals following; Fresh
Lemonade's `+` opened the dish screen on "Choose your size" without a request
being sent; Build Your Pizza and the sold-out dish did the same. The cart
survived the relaunch on its `Cart-Token`.

## Task 6.5 — When the order is refused
Branch `feat/checkout-failures`, PR #44. App only. 24 new tests, 655 in total.
Phase 6 is one task from done.

### What landed
`CheckoutFailure` classifies the refusal and `CheckoutErrorBanner` shows it.
A banner rather than a snackbar, because a refusal has to be read, acted on
and still be there afterwards — a missing postcode is fixed three fields away.

What the customer is offered follows the **kind**, not the message. A dropped
connection gets "Try again", because the identical order could work. A
rejected address does not, because it would be refused identically; it gets
the server's own per-field complaints instead. A rate limit gets neither — it
will work later, but not now, and a button would spend another attempt.

### The guard that was missing
The order now carries `expected_total`. WooCommerce refuses with a 409 when
the real total is **higher** than the one the customer agreed to — a price or
a fee that moved between the screen and the tap — instead of charging a total
they never saw. The refusal hands back the refreshed cart in its own body, so
the summary and the bar catch up without another request.

An early probe made the parameter look ignored: it only compares one way, and
the probe sent a number larger than the real total.

### The bug this task existed to prevent, found by its own test
The banner is inserted at the **front** of the checkout's list. Children are
matched to elements by position, so every section below shifted by one, failed
to match, and was rebuilt — new `State`, new controllers, and the name, phone
and notes gone. The one thing 6.5 promises is that a refused order keeps its
input, and the first version threw it away.

`ContactDetailsSection` is keyed now. Anything stateful below a conditionally
inserted sibling needs the same.

### Also found
WooCommerce entity-escapes its own error messages, so the total-mismatch
sentence arrives with `&#036;` where the currency symbol belongs. Every server
message now goes through `plainText()`, like every other field from WordPress.

### Verified on the device
On the OnePlus, with the wifi pulled between opening the checkout and tapping
the button: the banner scrolls itself into view, says "Your order was not
placed. Nothing has been charged.", and every field, the address and the
payment method are untouched. Wifi back on, "Try again" sends the identical
order and it lands as #67.

### What 12.2 inherits
A redirect gateway's abandoned payment is one more `CheckoutFailureKind`, and
the banner and the kept input are already there for it.

## Task 6.4 — The order received screen
Branch `feat/order-received`, PR #42, with the plugin half on `mobile-app`
(food-menu-pro#21). 20 new tests, 631 in total. Phase 6 is one task from done.

### What landed
`features/orders/`: the design's order-received screen, and the `CustomerOrder`
model Phase 7 will build on. The checkout's confirmation dialog is gone — a
placed order now navigates to `/order-received/{id}`, which **reads the order
back from the server**.

### Neither of the two obvious sources would do
`POST checkout` answers with the order, but its extension block is the
plugin's *schema* with defaults rather than what was saved, so the time the
customer chose is not in it. And `GET wc/store/v1/order/{id}` — which does
work with the app's bearer token — carries no order number, no date, no
payment title, and none of the plugin's fields, including the tracking token
the design's "Track order" button needs.

So the plugin grew `GET fmp/v1/app/orders/{id}`: the customer's own order,
with money in minor units like everything else the app parses, someone else's
order answered exactly as a missing one is, and the ASAP estimate reported
back on an order that asked for no time. Writing it turned up the ASAP label
and the currency block duplicated in two routes; both moved to `AppApiFns`.

### What is on the screen, and what is not
The design's tick, "Order placed!", the thanks line and the three tiles —
Order, the store's word for the type over its own estimate, and the total.

**"Track order" is not there.** Tracking is task 7.3 and there is nothing yet
for the button to open; the token it needs is already in this payload, so it
is a one-line change when that screen exists. Shipping a button that says
"not built yet" would have left exactly the kind of stale stand-in task 4.7
was raised for.

### A stretch in a scroll view is an infinite height
The three tiles share a height through `CrossAxisAlignment.stretch`, which
inside a `SingleChildScrollView` throws "BoxConstraints forces an infinite
height" — and arrives as a `pumpAndSettle` timeout several layers from the
cause. `IntrinsicHeight` is the fix. A throwaway probe test found it in a
minute where reading the stack traces had not.

### Verified on the device
Two real orders from the OnePlus. The screen shows `#64` / `#65`, "Delivery",
"ASAP" and `$3.95`, read back by id — the fixtures for the tests are captured
from the same endpoint. "Back to home" and the hardware back button both land
on the menu rather than dropping out of the app. Centring the content needed
a second pass: the first draft sat at the top, because `mainAxisAlignment` in
a scroll view has nothing to centre within.

## Task 6.3 — Paying
Branch `feat/payment-method`, PR #41, with the plugin half on `mobile-app`
(food-menu-pro#20). 13 new tests, 611 in total.

### What landed
The design's payment list, over a new `GET fmp/v1/app/payment-methods`. The
gateway on the order is the store's own id rather than the `cod` constant
task 6.2 left behind.

### The validation the task asked for already existed
`POST checkout` with a disabled gateway answers
`woocommerce_rest_checkout_payment_method_disabled`, naming it. So Pro adds no
validation of its own, deliberately — what it adds is the **list**. The Store
API's cart reports gateway ids and nothing else, and the words beside a radio
button are the merchant's: translated, and renamed often enough that "Cash on
delivery" cannot be a string in the client. A store that calls it "Pay the
rider" means it.

### Enabled, available, and supported are three different things
- **Enabled** is the store's setting, cart-independent — the new endpoint.
- **Available** is WooCommerce's answer for one cart, which can narrow by
  country or total — `Cart.payment_methods`, now parsed.
- **Supported** is this app's reach: cash on delivery is the only gateway v1
  can carry to a placed order. The server says which, so a site can widen it
  with `fmp_app_supported_gateways` without an app release.

An unsupported gateway is still drawn, dimmed and unselectable, because a
store running only card would otherwise show an empty section and no reason
why.

### Null is not empty
`PaymentMethods.offered` takes a nullable list of available ids. Null is "the
cart has not been read yet" and the whole list stands; an empty list is a real
answer — nothing can pay for this cart — and nothing is shown. Collapsing the
two blanked the section on first paint, and the two tests that disagreed about
it are what found it.

### Verified on the device
Cash on delivery renders with the store's own title and description, selected,
and an order placed from the handset is `cod` / "Cash on delivery" on the
server. Turning **bank transfer** on as well draws it above, dimmed, with
"Other methods are coming to the app soon." — tapping it does nothing and the
order still goes out as `cod`. The store was put back to cash-only afterwards.

## Task 6.2 — Placing the order
Branch `feat/place-order`, PR #40, with the plugin half on `mobile-app`
(food-menu-pro#19). 22 new tests, 598 in total.

### What landed
`POST wc/store/v1/checkout` behind the design's button. `OrderDraft` builds
the body, `CheckoutRepository` sends it, `PlacedOrder` reads the answer, and
`checkoutReadinessProvider` decides whether there is an order to place at all
— returning either the draft or the sentence to show.

The confirmation is a dialog for now; **task 6.4 replaces it** with the
design's order-received screen, which re-reads the order rather than trusting
the checkout response.

### Three things the server had to be asked
Probing the real route first was the only way to find any of them, and all
three are in `FINDINGS.md`:

- **The extension block is all-or-nothing.** Omit one of its nine keys and the
  whole request is rejected with `rest_invalid_param`, because the schema
  types them all as strings and a missing key is null. A delivery order still
  sends the pickup keys, and an app with no dine-in screen still sends the
  dine-in ones, empty.
- **WooCommerce wants a billing address even for pickup.** The design shows
  the branch instead of an address there, but an order with no street is
  refused whatever the type — so an address is needed to order at all, and the
  checkout says so differently per type.
- **The response's extension block is the schema's defaults**, not what was
  saved, so the order cannot be read back from it.

### The branch was not reaching the order
The free plugin stamps `fmp_location_name` from a posted field or the cookie,
and the app has neither — so every app order was filed under no branch, and
the per-slot counting, which matches orders on exactly that meta, never
counted one. A branch's cap could be exhausted by app orders while the app was
still being offered the slot.

Fixed in Pro rather than worked around in Dart: `AppBranchScope` already reads
`X-FMP-Branch` on every request, so it stamps the order too and resolves the
name from the term itself. The app sends nothing new, which is the point — a
name the client supplied could be stale or translated.

### A spinner behind a modal never settles
The first placement test timed out in `pumpAndSettle`, and the dialog was not
the cause: the button's progress indicator was still animating behind it,
because the busy flag was cleared in a `finally` that ran after the dialog was
dismissed. Clearing it first fixed the test and the screen, where a spinner
was quietly running under the confirmation.

### Verified on the device, both ways
Two real orders from the OnePlus against the dev store. The delivery one came
back as `fmp_order_time_type: delivery`, `fmp_delivery_date: November 10,
2026` and **no** `fmp_delivery_time`, which is ASAP — the plugin skips empty
values. The pickup one carried `fmp_pickup_time: 6:45 am`, the chip that was
tapped. Both are `customer_id: 8`, so the bearer token does reach the Store
API and Phase 7 will find them; both carry the billing and shipping address
from the book with the checkout's own name and phone; both are `cod`,
`processing`. The cart emptied behind the dialog and the tab badge cleared.

Cash on delivery had to be enabled on the dev store first — with no gateway at
all the Store API refuses every order. Recorded in `LOCAL_DEV.md`, and the
plan's open dependency now says so.

### Found while verifying, not fixed here
The **quick-add `+` on dish cards and menu rows still says "Add to cart is not
built yet"** — a Phase 2 stand-in that Phase 4 never picked up. Adding from
the dish screen works, which is why it survived. Written up as task 4.7 rather
than folded into this PR. *(Done: it needed a plugin field as well.)*

## Task 6.1 — The rest of the checkout screen
Branch `feat/checkout-screen`, PR #39. No plugin change — everything this
needs was already published by Phases 3, 4 and 5. 34 new tests, 576 in total.

### What landed
`features/checkout/`: the address block, contact details, the order summary
and the design's sticky total bar, around the fulfilment section task 5.4
already put there. `CheckoutScreen` moved out of `features/fulfilment` with
it — fulfilment is the type and the time, and the rest of Phase 6 (payment,
placing the order, the failure paths, order received) belongs beside the
screen that does it.

Payment is task 6.3 and placing the order is 6.2, so the card where the
design draws its payment list says so, and "Place order" validates and stops.

### One block, two sources
A delivery order needs the customer's address and a pickup order needs the
branch's, and the design draws the same pin-and-Change row for both. So the
block switches on `resolvedOrderTypeProvider` and reads a different feature
per arm — the address book, or the branch list. Pickup reuses the branch
picker sheet from 5.5 outright, and hides "Change" when the store runs no
branches, since the picker would open on a single row.

### Chosen by id, resolved on every read
The checkout stores an address **id**, never the address, and resolves it
against the book every time — exactly as the order type and the slot are
resolved. An address deleted, or a sign-in as somebody else, falls back to
the book's default rather than leaving the screen pointed at something the
server has never heard of.

### The input lives in a provider, not in the form
Name, phone and notes go into `CheckoutController` on every keystroke. Two
things already demand it: the address sheet and the address book both rebuild
the screen underneath them, and task 6.5 has to return to a checkout that
still has its input after a refused order.

That is also where two traps were, both in `FINDINGS.md`: writing
`controller.text` during `build` is a `setState` during build, via the Form
the field reports to; and one prefill flag for the card meant the phone —
which can arrive later, from the address — was never filled.

### Money is restated, never recomputed
The summary's rows are `CartTotalsRows`, extracted from the cart screen and
now shared, so the two cannot come to different conclusions about which lines
a cart has. The bar shows the cart's own `total_price`. Tax, fees and
automatic discounts are server-side arithmetic; a client that added them up
would disagree with the order it just placed.

### Running it found both spacing bugs
Tests cannot see either. `AuthField` reserves a blank helper line so the box
does not jump when an error appears — under the order notes, which cannot
error, that reserve read as a gap at the bottom of the card, and between two
fields that can, the message landed against the next label. The reserve is
now tied to having a validator.

Verified on the OnePlus against the dev store: the header follows the choice
("Delivery · ASAP", "Pickup · ASAP"), the address sheet switches Home to Work
and the block follows, pickup swaps the block to the branch with no "Change"
on this single-location store, and clearing the phone and pressing the button
scrolls the error into view. The iPhone could not be used — the live demo
site runs the released plugin and 404s the Phase 5 endpoints the screen opens
with.

### Left for the rest of the phase
The screen reads everything 6.2 has to submit, and nothing is stored that the
server has not confirmed. Task 6.6 is still open: a cart carried across a
branch switch can hold a dish the new branch does not serve, and this screen
does not yet say so.

## Task 5.5 — Choosing a branch, and the menu following it
Branch `feat/branch`, PR #38, with the plugin half on `mobile-app`
(food-menu-pro). 29 new tests, 542 in total. Phase 5 is complete with this.

### The gap 5.3 flagged, closed
The website scopes the menu to a branch on `woocommerce_product_query` with a
`fmp_location_id` cookie. The Store API fires neither, so a branch changed the
hours but not the dishes. It turned out to have a clean fix: the Store API's
`ProductQuery::get_results()` runs a plain `new WP_Query()`, so `pre_get_posts`
reaches every product listing, search and collection count. Pro hooks it, reads
an `X-FMP-Branch` header and merges in the free plugin's own `tax_query` —
including the arm that matters most, that a dish filed under no location is
sold everywhere.

The route is taken from `rest_pre_dispatch` rather than sniffed from the URI,
so the same header on `wc/v3` cannot change what an admin screen lists.

### A header, and what it costs
The branch has to reach the menu, the search, the counts and the cart. As a
parameter it would have to be threaded through every call site and the one
that was forgotten would quietly serve another branch's dishes. As a header
set by an interceptor it cannot be forgotten.

The cost: two branches produce identical-looking requests, so everything
scoped by the branch watches `activeBranchIdProvider` purely as a cache key.
That is a comment on four providers rather than a mechanism, and the part most
likely to be lost by someone tidying up.

### A provider the network layer awaits must never fail
`selectedBranchProvider` is read by the interceptor before every request, so it
cannot enter an error state and cannot retry — a throwing keystore has to mean
"no branch chosen", and Riverpod's retry backoff would hold every request
instead of letting the app run unscoped. A test that simulated an unreadable
keystore found both, by timing out at thirty seconds.

### Running it found the picker drawing under the cart bar
The sheet was shown from the menu tab's own navigator, and the shell paints the
floating cart bar in a Stack above that, so the bar covered the second branch.
`useRootNavigator: true`. The widget test pumps the sheet with no shell around
it, so there was no bar to be covered by — invisible until the handset.

### Verified on the device, A against B
Two probe branches, three dishes each, twelve sold everywhere. Searching
"Marg" under Probe South finds Margherita; the same search under Probe North
says "No dishes match". The list header goes 18 dishes to 15 on switching, and
the picker shows each branch's address with "Open now" or "Closed today".

### Left for Phase 6
**The cart is not revalidated on a branch switch.** The website drops lines the
new branch does not serve; the app cannot, so a customer can carry a dish
across. Recorded as task 6.6, and 6.2 now notes that an order has to carry the
branch **by name**, because the slot-counting queries match
`fmp_location_name`.

## Task 5.4 — The pickup/delivery toggle and the slot list
Branch `feat/fulfilment`, PR #37, with one plugin change on `mobile-app`
(food-menu-pro). First Dart of Phase 5 and the first consumer of the three
read endpoints. 54 new tests, 513 in total.

### What landed
`features/fulfilment/`: the order-type switch and the time row, on a new
`CheckoutScreen` that sits outside the tab shell as the design shows it. The
cart's "Go to checkout" now goes there instead of saying Phase 6. Contact
details, address, payment and the summary are 6.1 and drop in as further
sections.

Nothing about availability is decided in Dart. The server generates and judges
the list; the app renders it and remembers which chip was tapped. The type and
the slot are both **resolved** rather than stored as objects, so a type the
store switches off, or a slot that fills while the screen is open, falls back
instead of being submitted.

### One plugin fix was needed
A Store API cart line reports the **variation** id, and carries no parent
anywhere — verified by adding a pizza variation to a real cart. Per-dish order
limits and timed rules are set on the parent, so a cart holding a large pizza
silently missed the cap on the pizza. The client cannot resolve that, so the
slots route now does.

### Two Riverpod traps, both fetching the same slots twice
Caught by a test that counted calls; the duplicate was invisible on screen.
A `ref.watch` **after an `await`** registers late and rebuilds the provider
when that dependency settles. And a `Map` is never `==` to an equal map, so
publishing the cart as one re-triggered the fetch on every cart emission. Both
are gone: the request is a single value object, `SlotRequest`, and the cart is
published as the encoded string. Also `retry: null` on both providers, as the
cart controller already does.

### Running it on the device found what the tests could not
Against the dev store's four-slot schedule everything looked right. On the
OnePlus, pointed at a store open all day at a half-hour interval, the wrapped
chip list ran to nearly forty chips down the screen and pushed the rest of the
checkout out of sight. Switched to the design's single scrolling row, which is
bounded whatever the hours — and the reason I had avoided it does not apply in
a scroller.

Verified on the device after the change: the toggle switches the title, the
ASAP estimate and the chip format (delivery windows against pickup point
times), and tapping a chip moves the selection. The iPhone could not be used —
the live demo site runs the released plugin and 404s both endpoints.

### Fixtures are captured, not written
Six of them, taken from real responses on the dev store with a seeded
schedule: both types, a full slot, a closed day, a cart-blocked day and a
store that asks for no time at all. The store was restored afterwards and its
settings diffed against the backup.

## Task 5.3 — The branch list (plugin)
Branch `mobile-app`, PR food-menu-pro#16 — the first PR under the new rule that
all plugin work stays on one long-lived branch. The Flutter side is task 5.5.
No Dart changed. Phase 5's read endpoints are complete with this.

### It went into Pro, not the free plugin as planned
Locations *are* a free-plugin feature — `tpl-food-location` is registered in
`PostTypesController` and the term holds only what WordPress gives it. But
every per-branch **rule** is Pro's `fmp_loc_*` term meta, and the whole
`fmp/v1/app` namespace is Pro's too. Free can reference neither, and Pro
already depends on free, so there was only one direction this could go.

### The list is never empty
A store with no branches still has somewhere its customers collect from, and
the design's header says "Pick up from" on the first screen. So that case comes
back as one entry built from **WooCommerce's own store address**, with `id: 0`
— already what `branch=0` means to `/order-types` and `/slots` — and
`is_store: true`. The app has no empty case to code around.

The week is not inlined per branch; `/order-types?branch=<id>` answers it, and
repeating it per branch would make the payload grow with the store. Everything
here reads through `AppSchedules`, and the three routes were cross-checked on
the same branch to prove they agree.

### Two plugin bugs were in the way
**Coordinates were never saved.** The location screen renders Latitude and
Longitude, defaults them to Googleplex when empty and draws them on a map, but
they were missing from the save whitelist, so every value an admin typed was
dropped on Update. Fixing the save made the fake defaults actively dangerous —
pressing Update would have written a California coordinate into every branch —
so those went too, and the fields no longer hide behind the Google Maps switch.

**The address textarea corrupted its own value**, using `esc_attr()` on element
content and printing it on an indented line, so each save added more whitespace
and another layer of entity escaping. Fixed at the source, with a bounded
decode-and-trim on read for rows already damaged.

The coordinate fix had to be verified through a **real admin POST over HTTP**:
`filter_input_array( INPUT_POST, … )` ignores a hand-built `$_POST`, so a CLI
test returns null and looks exactly like the bug. Reverting the file and
re-posting showed the values dropped; restoring it showed them kept.

### The thing that changes the plan
**Branch selection does not reach the Store API.** The free plugin scopes the
menu with `woocommerce_product_query` and a `fmp_location_id` cookie, and the
Store API runs neither — so a branch changes the hours and the slots but not
which dishes come back. Task 5.5 cannot be done in Dart alone; it needs a
product-query filter in Pro's Store API layer first, mirroring the free
plugin's `tax_query` including its "no location means available everywhere"
arm. Flagged in `PLAN.md` and `FINDINGS.md` to agree before 5.5 starts.

Also recorded: an order records its branch by **name**, and the slot-counting
queries match on that name, so renaming a branch orphans the slot counts of
every order already placed against it.

### Verified on the dev store, then restored
Four branches, two of them children of a third: hierarchy, a branch with its
own pickup hours falling back to the store for delivery, an out-of-range
latitude coming back null, a branch with no coordinates, `open_now` true inside
a window and false outside, and a deliberately double-escaped address coming
back clean. Settings were backed up and diffed against the backup afterwards,
the probe branches deleted, the multi-location switch put back off, and the PHP
server stopped — it was not running before.

## Task 5.2 — Selectable slots (plugin, both of them)
Branches `mobile-app-slots` (PR food-menu-pro#15) and
`mobile-app-asap-estimate` (PR tlp-food-menu#4). The Flutter side is task 5.4.
No Dart changed.

### The website had no slot list to borrow
`pickup-delivery.js` hands the whole weekly schedule to a jQuery timepicker
that builds the times **in the browser**, and one AJAX call judges the single
slot the customer lands on. Neither half is reusable from a mobile client: one
is browser arithmetic, the other would be a request per slot. So
`GET /fmp/v1/app/slots` generates the list and judges every entry of it in one
answer — slot caps, per-window caps, per-product order limits and timed dishes.

### The thing most likely to have gone wrong quietly
The checkout stores `fmp_{type}_date` and `fmp_{type}_time` in the **site's own
display formats**, not ISO, because that is what the web inputs submit and the
Store API extension saves whatever it is handed. Slot counting then matches
those strings. An app formatting its own ISO times would have placed orders
that no slot limit counted and that the admin order column rendered unlike
every web order — and nothing would have errored. So every slot carries the
literal `value` to send, and `CONTEXT.md` says not to build one in Dart.

Counting goes the other way: it is keyed on **minutes since midnight**, because
the admin schedule screen writes 24-hour times while the checkout submits
12-hour ones, so one slot can hold both `13:00` and `1:00 pm`. Verified with two
orders written each way, both counted against the same slot.

### Timed products now answer about a moment, not just now
`check_single_condition()` only ever asked about `current_time()`. It takes an
optional timestamp now, with **null keeping every existing caller identical**,
so a cart holding a breakfast-only dish marks the afternoon slots unavailable
and names the dish. This extends what the plugin's feature means and was agreed
before building — the alternative was letting a customer preorder a breakfast
item for 3pm.

### ASAP needed a setting that did not exist
The design shows "ASAP (15 min)" and "ASAP (20–35 min)". The plugin's only
preparation setting is `delivery_preparation_day`, in **whole days**. So three
number fields were added: `pickup_prep_minutes`, `delivery_eta_min_minutes`,
`delivery_eta_max_minutes`. Blank quotes no estimate, so existing stores are
unchanged. Registration had to go in Pro — the settings save rebuilds the whole
option from `Fns::fmpAllSettingsFields()`, so an unregistered key is wiped on
every save — while the inputs had to go in the **free** plugin, which is why
this task has two PRs.

ASAP's own `value` is empty, because the plugin expresses ASAP by switching the
time picker off entirely. No slot limit can count such an order, so it is
offered only while the next real slot is still open.

### `/app/order-types` was refactored under it
Both routes have to agree about the same schedule, so the reading of it moved
into `AppSchedules`. 5.1's endpoint now calls that, and its output was diffed
before and after to prove nothing moved.

### Verified on the dev store, then restored
Two pickup windows a day with a per-window cap and Sunday closed; delivery with
Monday closed, a one-day lead and a seven-day window; per-branch schedule,
interval and cap, plus a 404 for a branch that does not exist; real orders
filling a slot; an exempt order correctly ignored; a per-product cap consumed
across a pickup and a dine-in order; a past-only window giving `no_times_left`;
an open day with no windows giving the whole day; every ASAP label variant.
Settings, orders, the branch term, the timed rule and the product meta were all
put back, and the settings option was diffed against its backup.

### Left undone, deliberately
`assets/js/admin-settings.min.js` is **not** rebuilt in the free PR, so the
three fields will not appear in admin until someone rebuilds it. That repo has
no lockfile and a build from pristine source already rewrites 13 assets; see
`FINDINGS.md`.

## Task 5.1 — Order types and their schedules (plugin)
Branch: `mobile-app-order-types`, PR food-menu-pro#14. The Flutter side is
task 5.4. First of Phase 5.

### The gap
The **write** path already existed — Pro registers a `food-menu-pro` Store API
checkout extension carrying `fmp_order_time_type` and the pickup/delivery
dates and times. Nothing exposed the **read** side, so the app could not tell
which types a store offers, never mind which days it is open.

### Read the settings the way the website reads them
An absent `enable_pickup` means **on**, so a store that has never opened the
settings screen offers both types. `lead_days` is `delivery_preparation_day`
for delivery and always zero for pickup. `last_date` is null when there is no
preorder bound rather than collapsing to today. And `time_required` is a
separate switch from `enabled`: with it off the customer picks no date or time
at all, so the app must skip the slot list rather than draw an empty one.

### Two things that would have been wrong to guess
An **open day with no windows** is a day with no stated hours, not a closed
one — and that is the dev store's own default state. And an **unknown branch**
now 404s instead of quietly returning the store-wide schedule, which would
have handed a deleted branch's customer the wrong opening hours. Both in
`FINDINGS.md`.

### Verified on the dev store
A seeded schedule with two pickup windows a day and Sunday closed; delivery
with Monday closed, a one-day lead and a seven-day preorder window; per-type
intervals and slot caps; both enable toggles; a branch with its own pickup
schedule falling back to the store's delivery one; and a 404 for a branch that
does not exist. Settings, the test branch and the multi-location toggle were
all restored afterwards.

No Dart changed in this task.

## Task 4.6 — Floating cart bar, and a cart that survives a restart
Branch: `feat/mini-cart`, PR #33. Phase 4 is complete with this.

### What was added
The design's floating bar — count, "View cart", subtotal — over the menu
branch only, because that is where a customer is while they fill a cart. A
badge on the Cart tab counting the same units. And the `Cart-Token` is now
kept in secure storage, so closing the app no longer empties the cart.

### The restore has to win the race
The Store API hands a fresh cart token to any request that arrives without
one, so restoring asynchronously "while the app starts" is not enough —
whichever request goes out first decides which cart the session is. A restore
landing a moment later orphans the saved cart.

`StoreSessionNotifier` became an `AsyncNotifier` whose `build()` reads the
token, and `StoreSessionInterceptor.read` is async and awaits it. That is the
same shape `AuthInterceptor` already uses for the keychain.

Only the cart token is stored: the nonce comes back on every response and is
short-lived. An expired token is dropped before it is sent; one that cannot be
decoded is kept, because the server is entitled to judge a shape this build
has never seen.

### The bar floats, so the screens make room
`cartBarInsetProvider` is the space to leave, and it is zero when there is no
bar — nothing is reserved for a bar that is not there. Both menu screens add
it to their bottom padding.

`HomeShell` watching `cartCountProvider` for the badge is also what triggers
the cart load at launch, which is what the restore needs.

### Verified on the Android device
A cart left with one Fresh Lemonade (`Large 15"`, $7.25) was still there after
a full stop and a cold start: the bar read "1 · View cart · $7.25", the tab
carried a badge of 1, and opening it showed the same line with its add-on. The
bar is absent on the cart screen and on a dish, as the design has it.

### Three things in FINDINGS
Why the restore must beat the first request. A widget test whose `Stack` was
sized to a `Text`, putting the bar where nothing could tap it — a miss that
reads like a widget ignoring the tap. And three tests that asserted on a
different fake from the one in use, two of which passed for the wrong reason.

## Task 4.5 — The cart
Branch: `feat/cart`, PR #32. Task 4.6 adds the floating mini cart and makes a
cart survive an app restart.

### What works now
The dish screen's Add button posts: `AddonSelection.toPayload()` goes straight
into `cart/add-item` under the plugin's extension key, the dish closes, and a
refusal is shown **in the server's own words**, which name the group. The cart
screen lists each line with what was chosen under the dish name, a quantity
stepper, a bin, the totals and the amount due. Empty is the design's own empty
state, not a blank screen, and "Clear all" asks first.

### Mutations are deliberately not optimistic
The wishlist's hearts update before the server replies, and that is right for
an idempotent flag. A cart line carries money: only the server knows what a
quantity change costs once the plugin's discounts and the add-on pricing have
had their say. Showing a total the server has not agreed to is the one thing a
cart must not do, so the line being changed is marked busy instead and the
screen redraws from the response. Every cart route returns the whole cart, so
that is one round trip, not two.

A failed change rethrows for the screen to show but leaves the cart as the
server last described it — a cart the customer is reading must not blank out
because one tap was refused.

### Read add-ons from the extension, not from `item_data`
`item_data` is the website's display copy, with the quantity baked into the
string as `x2` and no ids or prices. `item.addons` is task 4.3's block. The
row falls back to `item_data` only for a store too old to send the extension,
so an older plugin still shows something under the dish name.

### Verified on the Android device, against the dev store
Fresh Lemonade, `Large 15"` chosen, quantity 2 → added with the toast naming
it, dish closed. The cart showed `Large 15"` under the name, the line at
**$14.50** (2 × $7.25) and the same figure as subtotal, total and on the
checkout button. Stepping down to 1 redrew everything at **$7.25** and the
header at "1 item".

### Not built, on purpose
The **coupon field** and the **"Complete your meal"** carousel are in the
design and are v2 per `PLAN.md`. The discount row still appears when the
server applies one of its own. Checkout is Phase 6, so the button says so.

### Three things in FINDINGS
`DELETE cart/items` is the one route that answers with the items list rather
than the cart. A dish opened by deep link has nothing to pop, which `closeDish`
now handles for the close button too. And a test fake that fails "the next
call" fails the controller's own first read rather than the mutation under
test.

## Task 4.4 — Add-on selection on the dish screen
Branch: `feat/addon-selection`, PR #31. The first app-side consumer of the
add-ons endpoint (4.1) and the groundwork for sending selections (4.5).

### What the screen does now
Groups render under the dish's details, in the server's order: a one-of list
for `radio` and `dropdown`, a many-of list for `checkbox`, and the design's
"Special instructions" card shape for `text` and `textarea`. Each card carries
the group's rule ("Select one", "Select up to 3"), its description, and a
Required / Done / Optional badge. The add button runs a live total and names
the first unanswered group instead of adding.

### Rules are enforced twice, on purpose
`AddonSelection` is immutable and applies the same limits the plugin does —
one-of replaces, a tick past `max_selection` is refused with a message rather
than swallowed, a per-option quantity is clamped to **10** because
`AddonFields` clamps there. The server validates all of it again; the point is
not to trust the client but to stop the customer being told "no" after the
fact. `is_default` is honoured, which is why a required group can open as Done.

### Three decisions the design does not cover
A **dropdown** is drawn as a one-of list — the design has no dropdown, and on
a phone a list of three beats a menu that hides two. A group with
`option_quantity` gets a **small stepper** on the chosen row, built from the
bottom bar's own. A group's **description and rule line both show**, rather
than the description replacing the rule, which is what the first cut did.

### Verified on the Android device, against the dev store
Fresh Lemonade at $3.25: the required size group opened as **Done** with
`Small 9"` pre-ticked from `is_default`; picking `Medium 12"` replaced it and
the button went $3.25 → $5.75; ticking Mushrooms → $6.50; its stepper to 2 →
**$7.25**. That is the same 725 minor units the Store API charged for the
identical selection while task 4.3 was being verified, so the preview and the
cart agree.

### Not drawn yet
Option **images**. The payload carries one per option and nothing renders it:
the design's option row has no slot for a thumbnail, and the seeded data has
none. Say if wanted — it is a leading 36px image on the row.

### Two gotchas, in FINDINGS
The add-ons endpoint nests its `currency_*` keys while the Store API inlines
them, which fails silently as a missing `$`. And a widget test tapping a
target below the fold hits nothing without `ensureVisible` — it fails on the
assertion, looking exactly like a screen that ignored the tap.

## Task 4.3 — Add-ons on Store API cart items (plugin)
Branch: `mobile-app-cart-item-addons`, PR food-menu-pro#13. The Flutter sides
are tasks 4.4 and 4.5.

### The gap, measured before fixing
Task 4.2 got selections **into** the cart; nothing came back **out**. A cart
item carried `item_data` — the website's own name/value display strings, with
the quantity baked into the text as `x2` — and `extensions: {}`. So the app
could not tell which group a line belonged to, which option was chosen, what
the option cost, or what the dish cost before any of it. Confirmed against the
dev store first.

### Ids are recovered, not stored
A stored `fmp_addons` row holds only what the website needs to print it: the
group title, the chosen label, a price, a `field_name` and the field type. So
the group is looked up by its `field_name` and the option by matching the row's
value against the group's labels. That has a useful side effect — a cart filled
from the **web page** reads back through the app's own vocabulary too.

A group reworded after the line went into the cart gives `group_id: null`
rather than a guess, and the row is still reported, because its price effect is
real either way.

### Two totals, because one would be a lie
`addons_total` is the sum of the stored deltas, which is what the order line
item records. `addons_total_charged` is the add-on part of what was actually
charged. They diverge when the plugin's discount is set to `addon_total`.
`base_price` comes from asking the website's own `price_calculate()` what the
line would cost with its add-ons removed, so
`base_price + addons_total_charged == prices.price` holds by construction
rather than by arithmetic the app has to trust. See `FINDINGS.md`.

### A silent bug from 4.2, found by doing the read path
A group's id is its **key** in the stored add-on list, not its **position**,
and for global add-ons those differ. Task 4.2 read the position, so a selection
sent with the id the app was given landed on the wrong group or on none — with
nothing in the response to say so. On the dev store `Cutlery` is global group 1,
so every `group_id: "1"` the app sent was dropped. `AppAddonGroups` now carries
both identities and is the only place that reads them.

### Verified on the dev store
Dish with radio + checkbox ×2 + textarea: ids and per-option prices correct,
325 + 400 = 725 = `prices.price`. 20% on the dish only: base 260, charged 400,
sum 660. 20% on dish and add-ons: base 260, `addons_total` still 400, charged
320, sum 580. Global add-on by its published id: recorded, where before it was
dropped. Group renamed with the line already in the cart: ids null, price
effect intact, sum still closes. Item with no add-ons: `addons: []`,
`base_price` equal to the line price. Dropdown add-on over `GET /cart`:
395 + 325 = 720.

No Dart changed in this task.

## Task 4.2 — Add-on selections at add-to-cart (plugin)
Branch: `mobile-app-cart-addons`, PR food-menu-pro#12. The Flutter side is
task 4.4.

### The gap, measured before fixing
`cart/add-item` takes `id`, `quantity` and `variation` and nothing else, and
the website's own handler is driven by `$_POST` behind a nonce. So a dish with
a **required** add-on group went into the cart with no selections at all, at
base price, with the cart item recording nothing. Confirmed against the dev
store first, so the fix had something to be measured against.

### The app sends ids, not labels
The website matches options by their label text, which is display copy: it
carries quotes and entities, and it changes whenever the restaurant rewords a
topping. Ids are the indices task 4.1 already publishes, so the contract
survives a rename.

Those ids are then translated **back into the website's own input shape** and
handed to its `AddonFields`, so the cart entry is indistinguishable from one
the web page made — same `field_name` formula, same quantity clamp, same
reading of a non-numeric price. Pricing, the cart display, the order line item
and the admin screen all keep working with no second code path.

### The bug a wrong price caught
Checkbox and radio labels have to be **`esc_html()`-ed when matching**,
because the website compares against `esc_html( $option['label'] )` and its
form posts the already-escaped text from the rendered HTML. Sending the raw
label silently fails to match any option whose label contains a quote —
`Medium 12"` versus `Medium 12&quot;` — and the dish is added at base price
with the option recorded nowhere.

Nothing errored. It surfaced as a cart total that was 100 minor units short
(475 where 575 was expected), which is the only reason it was noticed at all.
A dropdown is the opposite: it wants the label `html_entity_decode`d with a
1-based position suffix. The two genuinely differ, and that is written down so
nobody tidies them into one.

### Seed data was on the wrong kind of dish
The add-ons seeded in task 4.1 went onto *Build Your Pizza*, which is a
**variable** product — and the website never renders add-ons on those. Moved
to *Fresh Lemonade*, which is simple. The endpoint itself skips variable
products for the same reason.

### Verified against the dev site
Every refusal (`required`, `too_few`, `too_many`, `too_long`,
`unknown_option`), the happy path priced exactly
(`325 + 250 + 2×75 = 725`), selections appearing in `item_data` through the
website's own cart display, the cart surviving a fresh request via session
restore, two different combinations making **separate cart lines**, optional
groups omitted adding at base price, and `min_selection` enforced after
temporarily raising it. Test cart cleared afterwards. No Dart changed.

## Task 4.1 — Product add-ons endpoint (plugin)
Branch: `mobile-app-addons`, PR food-menu-pro#11. Opens Phase 4; the Flutter
side is task 4.4.

### The plan had the storage wrong
`PLAN.md` said add-on definitions "live in the `fmp_product_addons` option".
They do not. They live in **`_fmp_product_addons` product meta**, per dish,
with a separate `global_addon_settings` option holding store-wide groups that
target dishes by id or by category. The plan has been corrected.

That mattered, because the two are an **either/or**, not a merge: a dish with
`_fmp_pa_global_override` set uses its own groups and ignores every global
one; otherwise it gets the globals that match it. Getting that backwards would
have shown customers add-ons the website does not offer.

### So the rule is asked, not reimplemented
`FrontendPAddon::addon_lists()` already decides it for the website, so the
route calls that rather than restating it. The app and the web page cannot
drift apart about what a dish offers, and global targeting comes along for
free. Verified all three branches: a dish with the override gets its own, a
dish targeted by a global gets that plus the all-dishes one, and an untargeted
dish gets only the all-dishes one.

### Public, unlike the rest of `fmp/v1/app/*`
The menu is public and the dish screen is reachable before sign-in, so a token
gate would hide add-ons from exactly the customer deciding whether to make an
account. Nothing in the response is customer data.

### Money needed no new client handling
Option prices come back as **minor-unit strings with a `currency` block in
WooCommerce's own `currency_*` key names** — the Store API's shape. The app's
existing `Money` and `Currency` parse it unchanged, so add-ons introduce no
second way to read a price.

### What the route refuses to guess
- A stored price is **free text**, so it can be `-`, `N/A` or empty, all
  meaning no charge. Non-numeric becomes zero, the same reading the website
  takes. Confirmed: `-` → `0`, `2.50` → `250`.
- A group with **no title or an unknown type is dropped** rather than sent
  with a guessed one — a nameless control on the dish screen is worse than an
  absent group.
- `free_label` is **resolved to a boolean** rather than passed through, since
  its empty value means "inherit" from a global setting the app cannot see.

### Dev site now has add-on test data
Three groups on *Build Your Pizza* (a required radio with price deltas, a
checkbox with `max_selection` 3 and a non-numeric price, a textarea with a
placeholder and char limit) and two global groups — one targeted at *Iced
Latte*, one applying to every dish. Task 4.4 will want them. Recorded in
`LOCAL_DEV.md`.

No Dart changed.

## Task 3.11 — Forgot password, and the Security section
Branch: `feat/account-security`. Consumes the endpoints from task 3.10 and
**closes Phase 3 for good** — the account-security gap raised in 3.1, 3.2, 3.7
and 3.9 is now shut.

### What shipped
Four screens: `ForgotPasswordScreen` and `ResetPasswordScreen` beside sign-in,
`ChangePasswordScreen` and `ChangeEmailScreen` behind a new Security card on
the account screen. The sign-in form gained a **Forgot your password?** link
that carries whatever address was already typed. The Edit profile email note
stopped saying "contact the restaurant" and now offers a **Change** button.

### Adopting the replacement session is the whole job
All four endpoints revoke **every** session and return a fresh pair, so a
screen that treats the response as a plain 200 leaves the app holding a token
the server has already forgotten — signed out on the next request, with
nothing on screen to explain it. `AuthController` adopts and persists each
one, and `FakeAuthRepository` returns tokens suffixed `_reissued` so a test
that forgets to assert the swap fails rather than passes.

### The flow never says whether an address is registered
`forgot-password` answers identically either way, so the screen advances to
the code step regardless. A screen that only moved on for real customers
would leak exactly what the server is refusing to.

### Three things the device found
1. **A stale validation message.** The code field kept "The code is six
   digits." after the code had been corrected, because a `FormField` holds its
   last error until `validate()` runs again. Fixed with
   `autovalidateMode: AutovalidateMode.onUserInteraction` plus an `onChanged`
   that clears the server error once the customer touches the field it named.
   Applied to the three new forms **and to the address form from task 3.9**,
   which had the same wart.
2. **`ScaffoldMessenger.of(context)` after `Navigator.pop`.** Both change
   screens popped and then asked for the messenger through a context that was
   already defunct. The messenger is taken before the pop now.
3. **Validation running before the rebuild.** Same shape as the address form:
   the validators read `_error`, so `validate()` had to move into a
   post-frame callback or it asked the widgets still holding the old one.

### Two renames
The submit buttons said "Change password" and "Change email", which are also
the screen titles. A button repeating its own heading reads as a second
heading, and it made the widget tests ambiguous — they are "Update password"
and "Update email" now. Same call as the address form's "Save address".

### Verified on the Android device
The whole forgot-password journey, signed out: the link carried the typed
address across, the code screen echoed it back, **the client-side check caught
a six-digit code that adb had truncated** before any round trip, and the real
code completed the reset, unwound the flow and landed on a signed-in account
screen. Server side: the code was consumed, the old password rejected with a
401, the new one accepted, and only one session left. The Security card shows
both rows. Test account restored afterwards.

20 new tests (339 total): the forgot screen advancing for a registered *and*
an unregistered address, rejecting a malformed one and reporting a 429; the
reset screen signing in, persisting, refusing a non-six-digit code and a short
password before the round trip, resending, and clearing both a stale client
error and a spent server one; change-password adopting the reissued token into
the session *and* the keychain, and placing a wrong current password on its
own field; change-email requiring the address twice, adopting the new session,
and landing an already-taken address on the right input.

## Task 3.10 — Account security endpoints (plugin)
Branch: `mobile-app-account-security`, PR food-menu-pro#10. **Agreed after
being raised in 3.1, 3.2, 3.7 and 3.9**; the Flutter half is task 3.11.

### What shipped
`forgot-password`, `reset-password`, `change-password` and `change-email`,
plus `AppPasswordReset` for the code itself.

### A 6-digit emailed code, not WordPress's reset link
`retrieve_password()` emails a URL to `wp-login.php`, which drops a mobile
customer onto a web page mid-flow and leaves them to find their way back.
Finishing in the app needs something typeable, and a 40-character key is not.

The trade is a million-value secret, so the defences are **time and attempts**
rather than length: 15 minutes, 5 guesses, either limit destroys the code, and
both routes are rate limited per IP and per account on top. Only an HMAC is
stored, which is worth less here than for an access token — a leaked row
brute-forces in a million hashes — but it keeps the plaintext out of the
database for the quarter hour it exists.

### The ordering bug the live test caught
The password was being validated **after** the code, and `verify()` consumes
the code on success. So a password that failed the length rule spent the code
and sent the customer back to their inbox for a new one. The first version
papered over it by issuing and emailing a replacement; the fix was to move the
validation ahead of the check, since nothing in it depends on the code. Both
orderings were exercised against the dev site.

### Not an account oracle
`forgot-password` answers identically whether or not the address is
registered, and swallows email failures for the same reason.
`reset-password` returns one error for an unknown address, a wrong code and an
expired one.

### Every one of them replaces the session
All four revoke every session and issue a fresh pair. The old password may be
exactly what is being reset *because* somebody else knows it, so other devices
lose their tokens; re-issuing keeps the app in hand signed in. **Task 3.11
must expect its token to be swapped by these calls** rather than treating the
response as a plain success.

`change-password` and `change-email` also require the current password on top
of a valid token — a token proves the phone, not the person.

### Written down rather than hidden
- **`change-email` sends no confirmation to the new address.** A typo locks
  the customer out of an address they can no longer prove they own. The
  current password is the bar instead.
- `validate_password()` is duplicated from `AuthApi` rather than shared,
  because that method is private and widening it would make a registration
  rule look like a shared contract.

### Verified against the dev site
Every route driven with curl: identical answers for known and unknown
addresses, the code stored hashed with its expiry, a wrong code incrementing
attempts, a weak password leaving the code pending and the same code then
working, the code consumed and all prior sessions revoked, change-password
refusing a wrong current password (403) / an unchanged one (400) /
anonymous (401) and then killing the old token, change-email refusing a wrong
password / an unchanged address / one already taken (409), the `billing_email`
mirror both updating a derived value and leaving a deliberate one alone, and
the limiter returning 429. Test account restored afterwards. No Dart changed.

## Task 3.9 — Address book
Branch: `feat/address-book`. Consumes the endpoint from task 3.8 and closes
Phase 3.

### What shipped
`features/address/` — `SavedAddress` and `AddressField` models, a repository
over the address half of `/me` plus `/address-fields`, the controller, the
book screen, the add/edit form and its two widgets. The Account screen gained
its third row.

### The form is not written in Dart
Which inputs exist, in what order, under what label, required or not, and
whether a state is a picker or free text all come from the server. On the dev
store (base country Bangladesh) the form draws **District** as a 64-option
picker and **Postcode / ZIP** with no required marker — a hard-coded US form
would have shown "State" and a required "ZIP Code", both wrong there.

`AddressFieldInput` picks its widget from `type` and `options`: a `country` is
a picker over the response's `countries` map, a `state` with options is a
picker and without them a text field, `tel` gets a phone keyboard. **A field
the server omits is not drawn at all** — `company` is absent in most locales.
Changing country refetches, and clears the state, because a state code from
the old country is meaningless under the new one.

Required-ness is the only validation the app does. Format is the server's
business: it knows a US ZIP from a UK postcode, and checking here would encode
that twice and get it wrong.

### Whole-book replace, kept in one place
`PUT /me` replaces the entire address book, so an omitted address is deleted.
Every screen writing its own list would eventually drop one, so
`AddressController` owns it: it holds the book, applies one change to a copy,
and sends the result. Add, edit, delete and set-default are all that one
operation underneath.

**Exactly one default is decided in the controller, not hoped for.** The
server promotes the first entry when nothing is marked, so sending two
defaults would silently pick one rather than honouring the choice.

### Telling "your input is wrong" from "another address is"
The server rejects with `fmp_app_invalid_address`, the offending field, **and
its index in the submitted book**. Because the book goes up whole, that index
is not necessarily the address being edited — an entry stored before the store
changed country can fail a save of a different one.

Only the controller knows where it put the address it was given, so it
resolves that and throws an `AddressSaveException` carrying
`isThisAddress`. The form lights up its own input only when that is true, and
otherwise says another saved address needs fixing. `ApiException` gained an
`index` field to carry it.

### Writes are not optimistic here
Unlike the wishlist. The server rewrites what it stores — a state code
resolved from a name, a formatted postcode, a `locality` only it can build
("Banani, Chattogram"). Showing a local guess and then correcting it would be
worse than waiting for the real answer.

### Two smaller things
- The wishlist and address book headers were identical, so the back button and
  title moved to `core/widgets/screen_header.dart` and the wishlist now uses
  it. Its tests passed unchanged.
- The form's submit button says **"Save address"** in both modes. It first
  said "Add address", which is also the screen title — a button repeating the
  heading reads as a second heading, and it made the widget test ambiguous.

### Verified on the Android device
Opened the book (two seeded addresses, no default, no badge — handled), added
one against the Bangladesh form including picking a district from the server's
list, and saw it saved with `country=BD`, `state=BD-10` resolved from the
name, and the server-built locality. Deleted it and **confirmed the other two
survived**, which is the whole-book replace working. The server promoted Home
to default on the first write, as documented.

34 new tests (319 total): the controller's add/edit/delete/set-default
preserving the book, both sides of the error-index split, and the screens'
list, empty, signed-out, error-retry, per-address actions and dark mode —
plus the form drawing the US and UK shapes differently, honouring an optional
field, and refetching on a country change.

## Task 3.8 — Address field metadata (plugin)
Branch: `mobile-app-address-fields` on `food-menu-pro`, PR food-menu-pro#9.
**A new task, agreed before building**, split out of what was task 3.8; the
app-side address book is now task 3.9.

### Why the plan changed
Starting the address form showed it could not be built correctly app-only.
`AppAddresses` validates against `WC()->countries->get_address_fields()`, so
the rules differ per country — and not only which fields are required.
WooCommerce renames them too. Measured against the dev store:

| Country | `state` | `postcode` | `city` |
|---|---|---|---|
| BD (base) | **District**, required, 64 options | optional | required |
| US | **State**, required, 54 options | **ZIP Code**, required | required |
| GB | optional, no list | **Postcode**, required | required |
| AE | optional, no list | optional | required |
| SG | optional, no list | **Postcode**, required | *optional* |
| HK | **State**, required, 3 options | optional | required |

There is **no public country list anywhere** — the Store API has no such
route (checked), and `wc/v3/data/countries` is key-authenticated. So the app's
only options were to pin every address to the store's base country, or to
hard-code one country's rules in Dart. Both are working around a plugin gap in
Dart, which this project does not do, so the choice went to the user and the
plugin endpoint was agreed.

### The route
`GET /fmp/v1/app/address-fields[?country=XX]` returns `default_country`, the
`countries` map for the picker, and `fields` for one country.

- **One country per request.** Every country's states at once would be tens of
  thousands of entries for a form that shows one country at a time.
- **`fields` is an ordered list, not a map.** WooCommerce orders address
  fields differently per country and that order is the answer; it is sorted by
  WooCommerce's own `priority`. Each entry is
  `{key, label, required, priority, type}`, plus `options` on `state` where
  the country has a state list.
- **Intersected with `AppAddresses::FIELDS`**, so the app is never told to
  collect something the address book would drop on save. A field WooCommerce
  omits is left out rather than padded back in — `company` is absent in most
  locales, and that absence is the answer.
- A base country the store does not sell to falls back to the first allowed
  one, so the app is never handed a default it cannot select.

### A cache header that did not survive
The answer is static per country, so it was given
`Cache-Control: private, max-age=3600`. The response came back
`no-cache, no-store, private`: **WordPress forces no-store onto every
authenticated REST response**, so a header set in the handler never survives.
Removed rather than left as a claim that is not true — the client holds the
answer for the session instead.

### Verified against the dev site
Driven with curl as a token-holding customer against a store selling to all
250 countries: the six countries in the table above, lowercase `?country=us`
normalising, an unknown country (400 `fmp_app_country_not_allowed`), and
unauthenticated (401). No Dart changed, so the app's analyze and test runs are
unaffected.

## Task 3.7 — Account screen and Edit profile
Branch: `feat/account-screen`. The design's screen 9, plus the form behind its
Edit button.

### What shipped
`features/account/` — `ProfileRepository` over `GET|PUT /fmp/v1/app/me`, the
red `AccountHeader`, a reusable `AccountRow`/`AccountRowCard`, the rewritten
`AccountScreen` and `EditProfileScreen`.

### Three of the design's six rows are not there
The design lists My orders, Wishlist, Saved addresses, Payment methods,
Notifications and Help & support. Three of them have nothing behind them:

- **Payment methods** shows `Visa 4242`. Card and PayPal are deferred to v2,
  and v1 is cash on delivery, so there is no stored card to name.
- **Notifications** shows `On`. Push is not in the plan at any phase.
- **Help & support** goes to a help centre that does not exist.

Rendering them would mean inventing a value and a destination, which is the
same call already made for the dish card's prep time. **Saved addresses is
also absent, but only until task 3.8** — the data is already on `/me`, the
screen is not built yet, and a row that goes nowhere is worse than no row.

So the screen ships **My orders** and **Wishlist**. Say the word if the empty
rows are wanted as placeholders; it is a few lines either way.

**My orders deliberately carries no count.** The orders endpoint is task 7.1,
and a `0` there would read as "you have never ordered" rather than "we have not
asked yet". The wishlist count is real, from the controller built in 3.6.

### The edit form writes back into the session
`PUT /me` returns the customer as the server now has them, and that result is
pushed into `AuthController.updateSession`. Without it the header would keep
showing the old name until the next sign-in, because the session — not a
provider over `/me` — is what the header reads. `updateSession` also persists
through `TokenStore`, so the change survives a restart; both are asserted.

**The PUT is partial.** Only the fields the form owns are sent, because the
endpoint treats an absent key as "leave alone" and a present one as "replace" —
sending a whole object would let this form wipe the address book it does not
even show.

### Email is shown but not editable
There is no endpoint for changing it. The form says so in a note rather than
offering a field the server would refuse. This is the third place the missing
account-security group has come up; it is still **task 3.9, still unconfirmed**.

### Verified on the Android device
Signed in, opened the header's Edit, changed the first name and saved: the
server took it (`first_name`, and `display_name` followed via the sync built in
task 3.2), the header updated to the new name and initials immediately, and a
force-stop and relaunch kept it. Test data restored afterwards.

18 new tests (285 total), **all pumped at the reported device's width** rather
than the default 800x600 — the lesson from the banner fix. They cover the
header, the two rows and the absence of the other four, the real wishlist
count, both navigations, the end-to-end save through to the session and the
keychain, each validation rule, the error path keeping the typing, the busy
state, a very long name and email, and dark mode.

## Banner card layout on a phone — reported from a device screenshot
Branch: `fix/banner-card-layout`. A defect in the task 2.5 carousel, found by
looking at the running app rather than by any test.

### What was wrong
Two things, both in `_BannerCard`:

1. **The title ran under the artwork.** The copy column was a hard-coded
   `width: 180`, and the artwork a hard-coded `width: 150` anchored to the
   right. Each is plausible alone; together they overlap on any card narrower
   than about 346pt. On the reported 360dp phone the card is ~319pt and the
   overlap measured **28.8pt** — enough to put "Chicken" behind the photo.
2. **The artwork was letterboxed.** `BoxFit.contain` in a full-height box left
   the card's red showing above, below and beside the photo, so it read as a
   floating rectangle instead of art bleeding off the card edge.

### Why the tests did not catch it
The banner widget tests pump at Flutter's default 800x600 surface, which is
wider than any phone. At that width the two hard-coded numbers have room and
nothing overlaps. **A layout bug that only appears below a certain width needs
a test that sets the width** — `tester.view.physicalSize`. Added, at the
reported device's own 1080x2400 @3x.

Neither failure throws, either. A `Stack` happily draws one child over another
and `BoxFit.contain` is a legal fit, so there is no overflow banner and no
exception to assert on. The new tests measure geometry instead: the title's
right edge against the artwork's left edge, and the `Image`'s `fit`.

### The fix: ratios, not pixels
The design's banner is a **fixed 330x160** card — text column 170 wide,
artwork 170 wide bleeding 10 off the right, inset 20 from the top, 120 tall,
with `border-radius: 60px 0 0 60px` and `object-fit: cover`. Those pixel
values are only meaningful at 330pt. Here the card is a fraction of the
viewport, so `_BannerMetrics` holds the design's numbers as **ratios of that
330x160 card** and derives everything from the actual card size.

The copy column is then derived by subtraction from the artwork's left edge
rather than stated independently, so the two can no longer drift apart — which
was the whole bug. It is floored at zero, because a derived width goes negative
before it goes small.

One deliberate departure: **the design lets its copy overlap the artwork by
20px**, relying on the rounded left edge to curve away under the text. That
only works at exactly 330pt, so the copy stops a gutter short of the artwork
instead. The rounded left edge is reproduced (`artworkHeight / 2`, which is the
design's 60 on a 120-tall band), so the band still reads as drawn.

### Verified on the Android device
Both seeded banners re-checked on the phone the report came from: copy fully
clear of the artwork, artwork filling its band and bleeding off the right edge
with the rounded left. 267 tests pass, including three new banner tests — the
overlap, the fit, and a 280pt card that would have produced a negative width.

## Task 3.6 — Wishlist screen and the hearts
Branch: `feat/wishlist-screen`. Consumes the endpoints from task 3.5 and
closes the client half of the wishlist.

### What shipped
`features/wishlist/` — a repository, a controller, the screen (design 10), the
heart and the wishlist row. Hearts went onto dish cards, menu rows and the dish
detail screen; the Account screen gained one row to reach the wishlist from.

### One load per sign-in, read by every heart
A grid of dishes means a dozen hearts on screen at once, so asking the server
per card would be a request per card for something one request already carries.
`WishlistController` loads the list once per sign-in and holds it;
`wishlistIdsProvider` derives the id set and every heart watches that.

`build()` watches `isSignedInProvider`, so signing in loads the wishlist and
signing out drops it with **no explicit invalidation anywhere**. The id set is
derived from the returned products rather than read from the response's
`product_ids`, because the two are the same thing and deriving it cannot drift.

### Optimistic, with the whole list as the undo
`toggle()` updates the list, then calls the server, and restores the previous
list on failure. A heart that waits for a round trip feels broken, and the
write is idempotent either way. Because the heart always sits next to a dish
the app has already loaded, favouriting can **prepend the product itself**, so
the wishlist screen is correct the moment the heart fills — no refetch.

Two details worth keeping:
- **`toggle()` awaits the first load before touching state.** Otherwise a tap
  during the opening request silently does nothing, and that window is exactly
  when a customer is first looking at the menu.
- **A 404 also invalidates the controller.** The dish has left the menu, so the
  held list is stale in more ways than that one heart; reverting alone would
  leave a dish on screen that the server has already dropped.

### The heart is shown to everyone
Signed out, tapping it opens sign-in rather than calling the API — the journey
the router was already built for ("the customer is sent here mid-task …
saving a favourite"). Hiding it would leave a signed-out customer no way to
discover that dishes can be saved. This **reverses the note written in
`CONTEXT.md` during task 3.5**, which said the heart should only be shown to a
signed-in customer; that section has been rewritten.

### Two places the design was followed, and one where it was not
- The wishlist screen uses its own compact **`WishlistRow`**, not `DishRow`.
  The design drops the description, rating and add button here, because the
  list is decisions already made rather than a menu to browse. The earlier
  `CONTEXT.md` note predicting `DishCard` reuse was wrong.
- The screen is **nested under the Account tab**, so the tab bar stays and
  Account stays highlighted, which is what the design shows.
- **The menu row heart is not in the design**, which draws hearts on the grid
  card and the detail screen only. `PLAN.md` asks for cards *and* rows, and
  being able to save a dish from the grid but not from the list of the same
  dishes is a gap a customer would notice, so it was added beside the name —
  not over the 76px thumbnail, which a 30px disc would dominate, and not next
  to the add button it would compete with.

### Riverpod's auto-retry had to be switched off
Riverpod 3 retries a failed provider build on its own with backoff. Left on, it
kept a timer firing while the customer sat on the error screen, meant `.future`
never completed with the error, and leaked a pending timer into every test that
rendered the Account screen. The screen already offers "Try again", so the
provider sets `retry: (_, _) => null`.

### Verified on the Android device, against the local site
Signed in, favourited from a dish card and from a menu row — both written
server-side, and the row tap did **not** also open the dish. The filled state
is shared across screens, so a dish favourited on the grid shows filled in the
list. Removed from the wishlist screen, saw the row go and the empty state
appear with the design's own wording.

Then the cross-device claim: two favourites were written **directly to the
server**, standing in for another device, and the app was **force-stopped and
relaunched**. The session restored and both came back — including
`Sold Out Special`, confirming out-of-stock favourites survive on purpose.

32 new tests (258 total): the controller's optimistic paths, revert, the 404
reload, the cap, the tap-during-load window and the signed-out case; the
screen's list, empty, signed-out, error-and-retry and dark-mode states; the
heart's fill, both write directions, the sign-in journey and its error wording;
and the hearts in a card and a row, including that the card heart does not
swallow a tap meant for the card.

## Task 3.5 — Wishlist endpoints (plugin)
Branch: `mobile-app-wishlist` on `food-menu-pro`. Opens the server half of the
wishlist; the Flutter half is task 3.6.

### What shipped
`GET|POST /fmp/v1/app/wishlist` and `DELETE /fmp/v1/app/wishlist/{product_id}`,
token-authenticated like the rest of `fmp/v1/app/*`. Two new files,
`app/Api/App/AppWishlist.php` (storage) and `app/Api/App/WishlistApi.php`
(routes), plus one line in `FMP::controllers()`.

### One meta row per favourite, not a serialized list
The decision the task turned on. A stored list would make every heart tap a
read-modify-write, and hearts are tapped fast — two taps 200ms apart are two
requests that both read the old list, and the second write silently discards
the first favourite. The customer sees a filled heart that is gone on refresh.

`_fmp_app_wishlist` is therefore a **repeated** meta key: adding is one INSERT,
removing is one DELETE, and there is no lost update to guard against — no
compare-and-swap, no lock, no retry. **Verified: ten simultaneous adds from an
empty wishlist kept all ten rows.**

Compare-and-swap was the first idea and does not work here. WordPress applies
`update_user_meta()`'s `$prev_value` guard under `! empty( $prev_value )`, so
the guard is skipped exactly when the previous value is an empty array — the
first-favourite case, which is the one that matters.

Ordering falls out of `umeta_id`, which is monotonic, so **no timestamp is
stored**; `all()` reverses the rows to put the newest favourite first. Nothing
in design 10 shows a date.

### GET returns products, not IDs
The wishlist screen draws the same dish cards as the menu, so bare IDs would
force a second round trip and hand the app a list it cannot render. The route
hydrates by dispatching `wc/store/v1/products` internally through
`rest_do_request()`, with `include` + `orderby=include` so the Store API
returns them in wishlist order. No second product serializer to keep in step,
and the `food-menu-pro` extension fields come along free — **confirmed in the
response**.

### What happens when a favourited dish leaves the menu
Hydration asks for `catalog_visibility=catalog`, the same visibility the app's
menu screens use, so the wishlist can never show a dish the menu hides. That
splits into two cases, both verified end to end:

- **Hidden, or unpublished** — drops out of the response but **stays in
  storage**, and comes back when the dish does. A dish pulled from the menu for
  an afternoon should not cost the customer their favourite.
- **Deleted outright** — pruned on read, since nothing will bring it back.

So `product_ids` is the IDs of what is in `items`, not of what is in storage:
the app uses it to decide which hearts are filled, and a heart it cannot show
must not be in the list. There is deliberately no `count` field, which would
have had to mean one or the other.

### Verified against the dev site
Every route driven with curl as a real token-holding customer: empty list, add,
add again (200, not an error), newest-first ordering, delete, delete again,
delete a dish never favourited, 401 unauthenticated on every method. Refusals:
unknown product and a page ID (404), a variation (400 — the heart is on the
dish, not an option), a hidden product (404), `product_id` missing or 0 (400).
Cap behaviour through the `fmp_app_wishlist_max_items` filter: over the cap is
409, and **re-tapping a filled heart still succeeds on a full wishlist**,
because the already-present check runs before the cap check. Two customers'
wishlists stay separate. Forced duplicate rows collapse on read and one DELETE
clears all of them.

Out of stock is deliberately allowed — saving a dish that has sold out is the
point of a wishlist. Not rate limited: the routes are token-gated, each write
is one indexed INSERT or DELETE, and the cap bounds growth.

**No Dart changed in this task**, so the app's analyze and test runs are
unaffected; the plugin has no PHPUnit suite and PHPCS is not installed in this
checkout, so the PHP was syntax-checked and then exercised live.

## Decisions — wishlist, banners, search
Recorded in `PLAN.md`:
- **Wishlist is in v1, server-backed.** New endpoints on the `mobile-app`
  branch store favourites against the customer's WP user, so they follow the
  customer between devices. Added as tasks 3.5 (plugin) and 3.6 (app), placed
  in Phase 3 because the data is account-scoped and needs auth first. **The
  heart stays absent from cards and rows until 3.6.** Confirmed first that
  neither plugin has any wishlist code and no wishlist plugin is installed.
- **Banners come from WordPress posts** in a dedicated category, read through
  `wp/v2/posts`. No plugin code and no new admin UI — the team edits them in
  WordPress today. Added as task 2.5. Needs an agreed category slug. The
  design's second banner advertises a coupon code, a v2 feature, so that one
  cannot be reproduced as drawn.
- **Search suggests categories when a search returns nothing**, so "pizza"
  offers the Pizza category instead of an empty screen. Client-side against
  the already-loaded category list. Added as task 2.6.

## Task 3.4 — Token persistence, auto-refresh, logout on 401
Branch: `feat/token-persistence`. Completes the client half of Phase 3 auth.

### What shipped
- **`TokenStore`** — Keychain on iOS, EncryptedSharedPreferences on Android,
  via `flutter_secure_storage` (the one new dependency). Not
  `SharedPreferences`: a refresh token is a bearer credential good for thirty
  days and the server accepts it from anywhere. Expiry is stored as an
  **absolute** timestamp, because the app may be closed for days and a
  lifetime captured at issue time would be meaningless on restore.
- **`AuthController` is now an `AsyncNotifier`.** "We do not know yet" is a
  real state: at launch the session is being read back, and treating that as
  signed-out would flash a sign-in prompt at somebody already signed in. The
  account screen shows a spinner for it.
- **Single-flight refresh.** Every caller awaits one shared future. This is
  correctness, not efficiency: the plugin rotates refresh tokens and revokes
  the session if a spent one is replayed, so two concurrent refreshes would
  sign the customer out.
- **`AuthRefreshInterceptor`** — a 401 triggers one refresh and one replay, and
  the retried request is marked so a second 401 gives up instead of looping.
- Failed refresh signs out and clears storage; a **network blip does not**,
  because losing a thirty-day session to a dropped tunnel is worse than
  retrying on the next request.

### Two bugs found while building it
1. **A `QueuedInterceptor` deadlocks on retry.** `dio.fetch` re-enters the
   interceptor chain, and the replayed request waits on the queue slot the
   error handler is still holding — the test hung for the full 30s timeout.
   Deduplication belongs in the controller's single-flight future, so the
   interceptor is a plain `Interceptor` now.
2. **A cold-start race.** `AuthInterceptor` read the token synchronously, so
   any request made while the keychain read was still in flight went out
   without its token. `readToken` is async now and awaits the restore.

### Verified on the Android device, against the local site
Signed in (session recorded server-side as `device="Android"`), **force-stopped
the app with `am force-stop` and relaunched** — still signed in, restored from
encrypted storage, with no sign-in flash. Then logged out, confirmed the server
session was revoked, force-stopped and relaunched again — still signed out.

**Auto-refresh is not yet observable on a device**, because no screen makes an
authenticated request until task 3.7 adds the account screen. It is covered by
17 new tests, including the burst case and the deadlock that broke it.

### Reactive, not pre-emptive
Refresh happens on a 401 rather than on a token that looks expired. One wasted
request per hour is cheap, and it keeps a single code path that has to work
anyway: the server can revoke a session at any time, so "the token looked valid
but was not" must be handled regardless.

## iOS on a physical device — what was actually wrong
Branch: `fix/ios-local-network`. Follows the Android/iOS signing work below.

The iPhone showed no products and "could not reach server". Three separate
things were going on, and two of them were me measuring the wrong thing.

1. **The app was never running.** A debug Flutter build cannot be launched from
   the iOS home screen; tapping the icon shows a black placeholder and the Dart
   code never executes. `devicectl process launch` reports success anyway, and
   the process exists, so "launched successfully" was not evidence of anything.
   **`--profile` is required on a physical iPhone.**
2. **iOS needs two permissions, not one.** `NSAllowsLocalNetworking` only
   relaxes ATS. Since iOS 14 a LAN connection also needs the Local Network
   privacy permission, which requires `NSLocalNetworkUsageDescription`. Without
   it the system denies the connection **silently, with no packets leaving the
   device**. Simulators do not enforce it. The key is now set.
3. **The dev server was hiding the evidence.** PHP's built-in server does not
   log requests handled by `router.php`, so a working REST API looks silent. A
   temporary `muplugins_loaded` logger gave ground truth and showed the iPhone
   (192.168.0.116) sending *nothing* while Safari on the same handset loaded
   the site fine — which is what finally separated network from app.

### How it was resolved
Habib opened up the live site, which runs the merged Pro plugin over **HTTPS**.
A public HTTPS host needs neither cleartext ATS nor the Local Network
permission, so it is now the iOS testing target. He confirmed **Account → Sign
in works on the iPhone** against it.

The residual "iPhone cannot reach the LAN dev site" problem is therefore unproven —
most likely stale privacy state from the installs that predated the usage
string. The `Info.plist` key is correct regardless and stays.

### The live site is now seeded
It started as a **non-WooCommerce** install, which usefully exercised the
fallback paths: registration fell back to `wp_insert_user`, and the address
endpoints returned a clean `503 fmp_app_woocommerce_missing` rather than
crashing. After WooCommerce was installed it was seeded to mirror the local
demo — 16 products (one variable, one out of stock, three on sale), 6
categories, 7 tags, 6 uploaded images and 2 banner posts. Verified through the
app's own API calls, then rendered on the Android device against the live site.

A test customer was created there: `claude.devicetest@foodmenu.test`.

## Device enablement — Android network config, iOS signing
Branch: `fix/android-network-config`. Not a planned task: it came out of
running task 3.3's work on the attached physical devices rather than only the
simulator.

### What was broken
- **Android could not reach the network at all.** Cleartext HTTP has been
  blocked by default since API 28 and the dev site is plain HTTP, so every
  request failed before leaving the device. The app had never been run on
  Android. Fixed with a debug-only network security config; release builds
  keep Android's HTTPS-only default.
- **A release build would have had no `INTERNET` permission.** Flutter's
  template declares it only in the debug and profile manifests. Would not have
  surfaced until the release phase — Phase 13 now, Phase 8 when this was written.
- **iOS device builds had no development team**, and once set, `com.foodmenu`
  turned out to be registrable under **only one** of the two Apple teams on this
  machine. See `FINDINGS.md` — it constrains release signing (task 13.2,
  numbered 8.4 when this was written).

### What running on a real device proved that tests could not
Driving the Android device with `adb shell input`, end to end against the dev
site: the menu, banners and categories loading over the LAN; a **real rejected
sign-in** rendering the server's own message in the error banner — the state
the simulator could not reach, and the one gap called out in task 3.3's PR; a
successful sign-in; **Google Password Manager offering to save the
credentials**, which confirms the `autofillHints` are wired correctly and is
pure platform behaviour no widget test can show; and logout clearing the
session both on screen and server-side.

The device label also came out right: the session the app created was stored as
`device="Android"`.

### One scare, and what it was
A sign-in kept returning 401 with visibly correct credentials on screen, while
the identical request from curl succeeded. A temporary `rest_pre_dispatch` log
showed the app's request was **byte-identical** to curl's — so the app was
fine, and the earlier failures were `adb shell input text` silently corrupting
the email. Recorded in `FINDINGS.md`, because it looks exactly like an app bug.

## Task 3.3 — Flutter auth flow
Branch: `feat/auth-flow`. First app-side task of Phase 3.

### The design has no auth screens
Its ten screens are home, menu, product, cart, checkout, success, orders,
order, account and wishlist. There is no sign-in, no register and no password
screen anywhere, and the account screen simply assumes somebody is signed in —
its **Log out** is a `toast()` stub like the rest. Both screens here are
therefore drawn from the design's own vocabulary: the `page` background, 16px
gutters, the `field` input fill with a `line` hairline, and the full-width
48px brand-red call to action from checkout. Recorded as an agreed decision in
`PLAN.md`, matching the one already taken for the address screens.

### What shipped
- `features/auth/domain/` — `AuthUser`, `AuthTokens`, `AuthSession` and
  `AuthValidation`. The validators are pure and Flutter-free, and **mirror the
  server's rules rather than inventing stricter ones**, so a form that passes
  locally is not then rejected by the API.
- `features/auth/data/auth_repository.dart` — the four auth routes.
- `features/auth/data/auth_controller.dart` — the session. `null` *is* the
  signed-out state, so no status flag can disagree with it. **In memory only**;
  task 3.4 persists it.
- `features/auth/presentation/` — `LoginScreen`, `RegisterScreen`, and the
  shared `AuthShell`, `AuthField` and `AuthErrorBanner`.
- `core/network/auth_interceptor.dart` — attaches the bearer token to every
  request except the auth routes themselves.
- The account screen now shows who is signed in and can sign out. Deliberately
  minimal — the design's full account screen is task 3.7.

### Decisions worth knowing
- **Both names are required at registration** even though the API treats them
  as optional, because WooCommerce requires `first_name` and `last_name` on
  every address and the design's checkout requires a full name. Collecting them
  once at signup avoids asking again at the first order.
- **Auth is pushed, not navigated to.** The customer is sent there mid-task, so
  the screens pop back with a result and the gated action resumes. There is no
  tab or destination for them, which also matches the design having none.
- **Logout always succeeds locally**, even if the server call fails. Leaving
  someone signed in because the network blipped is the worse of the two
  outcomes.
- **A 429 is not "retryable".** It will succeed eventually but not now, so the
  banner reports the wait from `data.retry_after` instead of offering a button
  that would spend another attempt.

### Core changes this needed
`ApiException` gained `retryAfter` and `field`, both lifted from the server's
`data` object, plus `isRateLimited`. `ApiClient` gained `put`, which task 3.7
needs for `/me`.

### Verified
`flutter analyze` clean, **209 tests pass** (51 new). Run on the iPhone 17 Pro
simulator against the dev site and looked at: sign-in and register in light and
dark, and the signed-out account screen. Field alignment, the brand red, the
`field` fill and the dark ramp all render as intended. The error banner is
covered by widget test rather than on-device, because `simctl` cannot tap and
reaching a populated error state needs input.

### Still missing
Password reset, and changing the account email or password — see the task 3.9
recommendation in `PLAN.md`. The sign-in screen deliberately ships **without** a
"Forgot password?" link rather than with one that goes nowhere.

## Task 3.2 — Profile and address book (plugin)
Branch: `mobile-app-me` on `radiustheme/food-menu-pro`, PR #7. Nothing in this
repo changes except these docs.

`GET|PUT /fmp/v1/app/me`, authenticated by the bearer token from 3.1.

### The design decided the data model
Checkout shows one address card — `Deliver to / 6391 Elgin St. /
Celina, Delaware 10299 · Home` — whose **Change** button is a toast stub, and
the Account screen has a **Saved addresses: 2** row that is also a stub. So the
design implies labelled, multiple addresses but never draws the screen for
them. Agreed: build the labelled address book, mirror the default into
WooCommerce, and draw the missing screens to match the app's existing design
language (new tasks 3.7 and 3.8).

WooCommerce models exactly one billing and one shipping address per customer,
so the book is new storage: entries in `_fmp_app_addresses` user meta with the
default ID in its own meta key, so "exactly one default" is structurally true
rather than something every write re-asserts. Fields use WooCommerce's own
names so the mirror is a straight copy and Phase 6's checkout payload needs no
translation layer.

### Payload the Flutter client will consume
```json
{ "user": { "id": 8, "email": "…", "username": "…", "first_name": "…",
            "last_name": "…", "display_name": "…", "phone": "…",
            "avatar_url": "…" },
  "addresses": [
    { "id": "11635e347477", "label": "Home", "is_default": true,
      "first_name": "…", "last_name": "…", "company": "",
      "address_1": "6391 Elgin St.", "address_2": "Apt 4B",
      "city": "Celina", "state": "DE", "postcode": "10299",
      "country": "US", "phone": "…",
      "locality": "Celina, Delaware 10299" } ] }
```

`locality` is pre-rendered server-side because only the server can resolve
`DE` → `Delaware`. `PUT` is partial; `addresses`, when present, replaces the
whole book.

### What the live run caught
Two real bugs, both fixed before the PR:

1. **Saving an address silently rewrote the account's contact phone.** The
   mirror was copying the address phone into `billing_phone`, which is also
   where `/me` reads `user.phone` from. Postal fields now come from the
   address, the contact phone stays owned by the profile, and
   `shipping_phone` takes the address's.
2. **`display_name` would not follow a rename.** The "was this generated?"
   check held a `WP_User` snapshot, but that object's magic getters read
   through the user meta cache that `wp_update_user()` refreshes — so the
   "before" values came back as the *new* ones. Snapshotted as plain strings
   instead.

### Verified against the running dev site
Empty book; two addresses with the design's own data; state accepted as both
`DE` and `Delaware`; per-country required fields for US/GB/AE/BD; invalid
state, postcode and country each rejected with the offending `field` and
`index`; the 20-address cap; partial `PUT` leaving the book intact; IDs stable
across an edit; default switching re-mirroring to WooCommerce; deletion by
omission promoting a new default; emptying the book; profile phone surviving an
address save; all three `display_name` cases; two customers unable to see or
affect each other's book; and cookie-authenticated admin requests to `wp/v2`
and the staff `fmp/v1` routes still returning 200.

### Gaps recorded, not fixed
Changing the account email or password. With password reset from 3.1 that is
now a cluster of three missing account-security flows, recommended as task 3.9
in `PLAN.md`.

## Task 3.1 — Customer auth endpoints (plugin)
Branch: `mobile-app` on `radiustheme/food-menu-pro`, PR #6. Nothing in this
repo changes except these docs.

Opens Phase 3. `fmp/v1/app/*` is now a real namespace with a bearer layer
underneath it, which 3.2 (profile) and 3.5 (wishlist) build on directly.

### What shipped
Four routes, all public by permission and gated on rate limiting and transport
instead:

| Route | Limit |
|---|---|
| `POST /fmp/v1/app/auth/register` | 5/hour per IP |
| `POST /fmp/v1/app/auth/login` | 20/15min per IP, 15/15min per account |
| `POST /fmp/v1/app/auth/refresh` | 60/5min per IP |
| `POST /fmp/v1/app/auth/logout` | idempotent, `all_devices` option |

- `AppAuthentication` filters `determine_current_user`, so a bearer token makes
  capability checks, WooCommerce customer sessions and `get_current_user_id()`
  behave as they do for a logged-in browser. This is the piece that unblocks
  every later authenticated route. A cookie session still wins, so the plugin's
  React dashboards are untouched.
- `AppTokens` mints opaque `fmpa_{user_id}_{session_id}_{secret}` tokens and
  stores only HMAC-SHA256 hashes of the secrets in `_fmp_app_sessions` user
  meta. Refresh rotates the pair and detects reuse: replaying a spent refresh
  token revokes the session.
- `AppRateLimit` holds fixed-window counters in transients, keyed on
  `REMOTE_ADDR`.
- `AppApiFns` carries the shared user payload, the HTTPS check and the
  `no-store` header, ready for 3.2 and 3.5.

### Response shape the Flutter client will consume
```json
{ "token_type": "Bearer", "access_token": "fmpa_…", "expires_in": 3600,
  "refresh_token": "fmpa_…", "refresh_expires_in": 2592000,
  "user": { "id": 8, "email": "…", "username": "…", "first_name": "…",
            "last_name": "…", "display_name": "…", "phone": "…",
            "avatar_url": "…" } }
```

### Verified against the running dev site
Register returning 201 with the `customer` role and the phone in
`billing_phone`; login by email; a bearer token resolving `wp/v2/users/me`;
rotation issuing a new pair and killing the old access token; replay of a spent
refresh token revoking the session and both rotated tokens; single-session and
all-devices logout; logout idempotent on an already-dead token; the 10-session
cap evicting oldest-first; an expired access token rejected while its refresh
token still recovers the session; both login buckets and the register bucket
tripping at their stated thresholds; `no-store` on every token response;
registration refused when the WooCommerce setting is off; a non-`fmpa_` bearer
token left unclaimed; and cookie-authenticated admin requests to both `wp/v2`
and the staff `fmp/v1` routes still returning 200.

### Gaps recorded, not fixed
Password reset, email verification and social sign-in are outside 3.1 as
planned — see the open dependency in `PLAN.md`. PHPCS could not be run: the
plugin's `composer cs` needs a `phpcs` binary that is not installed, and
`vendor/` holds only the autoloader.

## Task 2.7 — Ingredients and nutrition (plugin + app)
Branches: `mobile-app` on `radiustheme/food-menu-pro` (merged as #5), and
`feat/dish-food-data` here.

Completes Phase 2. The blocker from task 2.4 is gone.

### Plugin side — food-menu-pro#5
- `PostTypesController::taxonomies()` honours an optional `object_types` key,
  **merged with** `food-menu` rather than replacing it, so no site can lose an
  association. Ingredient, nutrition and unit gain `product` in
  online-ordering mode, following the free plugin's `food-location` pattern.
  `food-menu-tag` deliberately left alone — products have `product_tag`.
- A **separate, self-contained** metabox writes the fields on products.
  `Admin\Metabox\PostMeta` was not touched: its save is guarded by
  `TLPFoodMenu()->post_type !== $post->post_type`, and relaxing that guard
  would run the whole `singleFoodMetaFields()` loop on every product save.
- The save requires **its own nonce to be present**, so a programmatic
  `$product->save()` or a REST update cannot look like an empty form and wipe
  the rows. Verified against all three paths.
- Storage is byte-identical to the post type's, so
  `FnsPro::get_fm_ingredient_list()` keeps working unchanged.
- Exposed through `woocommerce_store_api_register_endpoint_data` on the
  product schema, under the existing `food-menu-pro` namespace.

### App side
- `FoodDataRow` parses the extension block, tolerating every level being
  absent — a site on an older plugin simply shows no sections.
- Rows with an empty name are dropped rather than rendered as a blank line,
  and a row with no amount still renders its name, because the amount is
  optional in the admin.
- `FoodDataSection` renders a labelled list rather than a table: a two-column
  table collapses badly once an ingredient name wraps.
- Added `NSAllowsLocalNetworking` to the iOS `Info.plist`. iOS blocks
  cleartext HTTP, so the app could not reach an HTTP dev or staging site at
  all. Scoped to local-network addresses, so production still requires HTTPS.
  **Android has no equivalent yet** and will need one before it can reach an
  HTTP dev site.

### Found by running the app on a simulator
Ran the app on an iPhone 17 Pro simulator against the dev site — the first
time it has been run rather than only tested. Two things only visible that
way:

- **The dish screen was showing the bottom tab bar.** The design shows it on
  home, menu, cart, orders, account and wishlist only
  (`showTabs=['home','menu','cart','orders','account','wish'].includes(sc)`),
  not on a dish, which is full-screen with its own close button. The route was
  nested inside the shell in task 2.3; it is now top-level and pushed, so it
  covers the bar and pops back. Checkout, order received and order tracking
  belong there too. Two tests lock it.
- iOS blocked the dev site outright until `NSAllowsLocalNetworking` was added,
  so the app could not have reached any HTTP backend at all.

158 tests pass, `flutter analyze` clean.

## Task 2.6 — Category suggestions on an empty search
Branch `feat/search-suggestions`

Closes Phase 2, apart from blocked task 2.7.

- `suggestCategories()` is a pure function in `features/menu/domain`, so the
  matching rules are testable without a widget. Matched against the categories
  **already loaded for the chip row**, so a dead-end search costs no extra
  request.
- Handles singular/plural **both ways** — "burger" finds Burgers, "pizzas"
  finds Pizza — and whole words inside longer names, so "course" finds Main
  Course. Ranked, so an exact match beats a partial one.
- **It relates words; it does not guess at synonyms.** "italian" does not find
  Pizza and should not — a wrong suggestion is worse than none, because it
  sends the customer somewhere they did not ask for.
- A substring-only match needs **four characters or more**. Three is
  coincidence ("ink" inside Drinks); four is usually intent.
- Tapping a suggestion clears the **search field's text** as well as the
  query. Leaving "pizza" in the box while showing the Pizza category reads as
  the search having worked.
- `browseCategory()` sets the category and clears the search in one state
  change, so the list is not rebuilt twice.

One test correction worth recording: my first expectation said a four-letter
substring should not match, which contradicted the threshold rule I had just
written. The rule is the sensible one, so the test now documents it instead.

149 tests pass, `flutter analyze` clean.

## Task 2.5 — Banner carousel from WordPress posts
Branch `feat/banner-carousel`

- Reads posts in the **`app-banners`** category through `wp/v2/posts`: title,
  excerpt, featured image, and the first post tag as a badge. No plugin code
  and no custom fields — the team edits banners in WordPress today.
- **The category is resolved by slug, never by id.** Term ids differ between
  the dev site and production, so a hard-coded id would silently return
  nothing live. Costs one extra request, which is the right trade.
- One request fetches artwork and tags with the posts, via
  `_embed=wp:featuredmedia,wp:term`, rather than one request per banner.
- Prefers a sized rendition over `full`, which can be a multi-megabyte upload.
- **Banner failures resolve to an empty list, not an error.** A banner is
  decoration; a down posts endpoint must not take the menu with it. Nothing
  published means no carousel at all rather than an empty band.
- Set the category up on the dev site and seeded two banners using the
  design's own artwork, so this was built against real payloads. Saved as a
  fixture.

Extracted `plainText()` into `core/util/html_text.dart` and routed the two
existing copies through it. It now also decodes **numeric** entities, which
matters because `wp/v2` returns an ampersand as `&#038;` rather than `&amp;` —
the old copies would have rendered that literally.

Also tightened the screen tests: they now override the banner repository
instead of reaching the real posts endpoint and relying on the error fallback
to hide a live request.

**Still open:** a banner opens the full menu, because `wp/v2/posts` exposes
only registered meta and registering a field needs plugin code. Per-banner
targets are a small follow-up.

132 tests pass, `flutter analyze` clean.

## Task 2.4 — Food tags on the detail screen (ingredients and nutrition blocked)
Branch `feat/dish-details`

Delivered the part that is reachable and stopped short of the part that is not.

- **Food tags ship**, via WooCommerce's `product_tag` taxonomy, which the Store
  API returns as `tags` on every product. Seeded seven tags across nine dishes
  on the dev site so this was built and tested against real payloads.
- `FoodTags` renders tinted pills, with a leading icon for seven common
  dietary slugs. Matched on **slug, not label**, so renaming a tag in
  WordPress does not silently drop its icon. An unrecognised tag renders as a
  plain pill rather than getting a guessed icon.

- **Ingredients and nutrition are not buildable** and are now task 2.7,
  blocked pending a decision. The plugin stores them as `_ingredient` and
  `_nutrition` post meta on its own `food-menu` post type; the Food Data
  metabox and all four `food-menu-*` taxonomies are registered for that post
  type only, never for `product`. The app reads products, because online
  ordering requires it, so there is no path to the data — and no admin UI that
  could even enter it against a product. Full trace and three options in
  `FINDINGS.md`.

Note the tags shipped are *not* the plugin's `food-menu-tag` taxonomy, which is
equally unreachable; they are the WooCommerce equivalent.

115 tests pass, `flutter analyze` clean.

## Task 2.3 — Product detail screen
Branch `feat/product-detail`

- Hero image with scrim and close button, details card, sticky bottom bar with
  a quantity stepper and the add button carrying a live line total.
- Nested route `dish/:id` under the menu tab. A non-numeric id resolves to -1
  and lands on the screen's own not-found state rather than crashing.
- **Seeded a variable product and an out-of-stock product** on the dev site
  so this was built against real payloads instead of hand-written JSON. Both
  are saved as fixtures.

**Two API traps the real payloads exposed**, now encoded in the model:
- `low_stock_remaining` is **0** on an out-of-stock product, so rendering it
  unguarded gives "Only 0 left". `Product.lowStockWarning` returns null unless
  the dish is in stock and the count is above zero, and a test pins it.
- `is_purchasable` stays **true** when a dish is sold out, so it alone cannot
  gate the add button. `Product.isOrderable` requires stock as well.

Also: the API supplies its own `stock_availability.text` ("Out of stock"),
already translated by the site, so that wording is preferred over copy a store
owner cannot change.

A variable dish shows a **range** and asks to "Choose options" rather than
offering a line total, because no single price exists until a variation is
picked. A 404 reads "This dish is no longer on the menu." rather than a
generic network message.

Deliberately not built here, each belonging to a later task: add-on groups
(4.4), special instructions (4.5), the favourite heart (3.6), and
ingredients/nutrition/tags (2.4).

111 tests pass, `flutter analyze` clean.

## Task 2.2 — Menu list: search, category filter and pagination
Branch `feat/menu-search`

- New `/menu` screen, nested under the menu tab so the bottom bar stays and
  the tab keeps its own back stack. Reached from the landing header's search
  entry and from "See all".
- `ApiClient.getPaged` reads WordPress's `X-WP-Total` and `X-WP-TotalPages`
  headers, because the Store API reports totals as headers rather than in an
  envelope — the body alone cannot say whether another page exists. A missing
  header is treated as one page, not zero, so a header-stripping proxy does
  not make every list look empty.
- The dish count shows the **server's** total, not how many have loaded.
- Search is debounced at 350ms, but **clearing the box skips the debounce**,
  so wiping a query feels instant.
- Changing the query rebuilds the list from page 1 rather than appending, and
  a page that lands after the query changed is discarded.
- A failed later page keeps the loaded rows on screen and offers a retry,
  instead of blanking the list.
- `DishRow` strips HTML from `short_description` with a small tag/entity
  replacement rather than pulling in a parser for one line of text.

**A search finding worth a decision:** WooCommerce's `search` matches product
names, not categories. Searching **"pizza" returns nothing** on the seeded
menu, even though there is a Pizza category holding Margherita and Pepperoni.
A customer typing a cuisine rather than a dish name hits an empty screen.
Fixable by also matching category names and offering them as suggestions, but
that goes beyond the design, so it is flagged rather than built.

**Three test-writing traps worth recording**, all of which produced false
failures before the assertions were corrected:
- `ListView` builds lazily, so counting rendered `DishRow` widgets measures
  the viewport, not the page size.
- The count header is disposed once scrolled out, so it cannot be asserted
  after a fling.
- `find.text('Dish 7')` also matches the search field when the query is a
  dish name, so row assertions are scoped to `DishRow`.

96 tests pass, `flutter analyze` clean.

## Task 2.1 — Menu landing screen and categories
Branch `feat/menu-landing`

- `MenuRepository` reads `products` and `products/categories` from the Store
  API. Both are public, so the menu loads before anyone signs in. Verified the
  exact queries against the live site, including `hide_empty` and
  `catalog_visibility=catalog`, so the menu never lists a dish that fails at
  add-to-cart.
- Empty categories are filtered in the repository, not the UI: a chip leading
  to an empty list is never useful, and only this layer sees the count.
- Screen renders the design's red header (address, greeting, search entry),
  the category chip row with a leading **All** chip, a section title that
  follows the selection, and a responsive dish grid. Pull to refresh.
- `DishCard` shows image, name, rating, price and the add button. A dish
  needing choices routes to the detail screen rather than disabling its add
  button, which would read as out of stock.
- The rating row is replaced by "No reviews yet" at zero reviews, because
  "★ 0.0 (0)" reads as a bad score rather than no score.

**Two layout bugs the tests caught**, both fixed structurally rather than by
tuning numbers:
- The card overflowed 11px vertically with a fixed image aspect ratio. The
  image is now `Expanded`, so it absorbs whatever height the text block
  leaves — which changes with the platform text scale.
- The price row overflowed 24px horizontally on a discounted dish, where two
  prices sit side by side. It is a `Wrap` now, so the struck price drops
  below on a narrow card.

**Three things the design shows that are deliberately not built**, because no
data source exists:
- the **promotional banner carousel** — nothing in either plugin supplies
  banners, the design's content is hard-coded, and one banner advertises a
  coupon code, which is v2;
- the **favourite heart** on each card — needs the wishlist decision;
- the **per-dish prep time** — no Store API field supplies it.

Faking any of them would put a number on screen the backend cannot stand
behind. The header's address and greeting are placeholders for the same
reason, pending branches (5.5) and accounts (3.3), and are passed in from the
screen so the invented copy sits in one visible place.

84 tests pass, `flutter analyze` clean.

## Fix — rebuild dark mode from the design's own theme map
Branch `fix/dark-mode-from-design`

A second design export, `designs/Food Ordering App.html`, turned up carrying a
real `THEME` object with `light` and `dark` sets over the same role names,
applied as CSS custom properties. It supersedes the dark palette derived in
task 1.3, which was wrong in three ways:

- **The brand red does not change in dark mode.** The design declares
  `RED = '#F20800'` as a constant *outside* the theme map. Task 1.3 lifted it
  to `#FF5436` for contrast; the design does not. A test now pins it in both
  modes so the "improvement" cannot come back.
- **The dark ramp is cool, not warm.** Real values are `#0A0A0A` / `#111112` /
  `#1C1C1E` / `#2C2C2E`. Task 1.3 guessed warm browns to match the warm light
  canvas.
- **Nine roles were missing**: `muted2`, `chip`, `field`, `contrast`, `ring`,
  and the `okbg`/`okfg` and `warnbg`/`warnfg` semantic pairs.

Token and palette role names now mirror the design's map one-to-one, so a
value can be checked against the design without translating vocabulary. Two
light values also corrected: `muted` is `#6E6E6E` (not `#7A7A7A`, which came
from inline styles in the earlier export).

`AppPalette.lerp` and `copyWith` both drive off a single role list, so a role
added to the class cannot be silently forgotten by either.

**One invented value remains**: the design's light `ring` is
`var(--ring)`, self-referential and defined nowhere, so light mode has no ring
colour to copy. `#D8D8D8` is my choice and is flagged in `AppTokens` for the
designer to confirm. Dark mode uses the design's `#55555A`.

70 tests pass, `flutter analyze` clean.

## Task 1.4 — Store API models
Branch `feat/store-api-models`

- **`Money` holds amounts as integer minor units.** The Store API sends prices
  as *strings in minor units* beside a `currency_minor_unit` exponent, so
  `"395"` is **$3.95**, not $395. Parsing those as a decimal is the easiest
  way to ship a menu priced a hundred times too high. Amounts stay `int` end
  to end, so totals cannot drift by a cent — there is a test adding one cent a
  hundred times and landing on exactly $1.00.
- `Currency` is parsed from whichever price block is at hand, because the API
  repeats the metadata on every one. Formatting uses the site's own separators,
  prefix and suffix, so a store set to `1.234,56 kr` renders that way with no
  locale knowledge in the app. Covered for 0-, 2- and 3-decimal currencies.
- `Product.prices.isDiscounted` is derived from the prices rather than the
  `on_sale` flag, because the two disagree when a scheduled sale lapses but
  leaves `sale_price` populated.
- `CartItem` is keyed by the server's `key`, not the product `id`: the same
  dish added twice with different add-ons is two lines sharing one id, so
  updates and removals must address the key.
- `CartItemData` is where Phase 4's add-ons will surface — the Pro plugin
  writes them via `woocommerce_get_item_data` and the Store API returns them
  verbatim.
- `totals.totalShipping` is **nullable**, not zero: a pickup order never
  calculates shipping, and zero would read as free delivery.
- `QuantityLimits.clamp` steps **down** to the nearest allowed multiple, so a
  stepper never silently charges for more than was asked.
- Tests run against **fixtures captured from the running dev site**
  (`test/fixtures/`), so they fail if the Store API's shape changes rather
  than if invented JSON does. 66 tests pass, `flutter analyze` clean.

## Task 1.3 — Design system: tokens, typography, light and dark themes
Branch `feat/design-system`

- `AppTokens` holds every raw value from the design — brand `#F20800`, the
  neutral ramp, the 12/14/16/18/20 radius scale and the 2→24 spacing run.
  Nothing outside that file hard-codes a hex or a radius.
- `AppPalette` is a `ThemeExtension`, so a widget calls
  `AppPalette.of(context)` and gets the right values in either mode without
  asking which one is active.
- **Plus Jakarta Sans is bundled, not fetched.** Only a *variable* font is
  published upstream, so weights are driven with
  `fontVariations: [FontVariation('wght', …)]` **as well as** `fontWeight`.
  Setting `fontWeight` alone renders the whole scale at one weight — it looks
  like the theme ignoring the design, and a test guards against it.
- Theme styles buttons, inputs, chips, cards, nav bar and sheets from the
  tokens, so most screens need no local styling. The primary CTA matches the
  design exactly: 48px tall, 14px radius, 14/700 label.
- `DishImagePlaceholder` draws the design's 135° stripe fill for dishes with
  no photo. It is in `core/widgets` because home, menu, cart, upsells and
  order thumbnails all use it.
- **Dark mode is derived, not designed.** The design is light-only, so the
  dark surfaces are warm neutrals matching the warm light canvas, and the
  brand red is lifted to `#FF5436` because `#F20800` reads muddy on dark and
  its contrast with white text is already marginal. Worth a designer's review.
- Verified the font actually ships: it appears in `FontManifest.json` and
  `build/flutter_assets`. 34 tests pass, `flutter analyze` clean.

## Task 1.2 — HTTP client, error mapping, Store API session
Branch `feat/http-client`

- `ApiClient` wraps dio and speaks only in `ApiException`, so no feature layer
  ever imports dio's error types. URLs are built from `AppConfig`, so a feature
  never concatenates a base URL itself.
- `ApiException` classifies failures as network / timeout / http /
  malformedResponse / cancelled / unknown, and lifts `code` and `message` out
  of the WordPress REST error body (`{code, message, data:{status}}`), which
  both the Store API and the plugin use. Exposes `isRetryable` and
  `isAuthFailure` so screens decide what to do without inspecting statuses.
- `StoreSessionInterceptor` carries the Store API's `Nonce` and `Cart-Token`
  between requests. **It harvests them from error responses too** — a 401 for
  a missing nonce still returns a usable `Nonce`, so reading only successful
  responses would leave a client that can never make its first write. Verified
  against the running site before writing the code.
- A response carrying only one of the two headers no longer erases the other,
  and a header set deliberately by a caller is never overwritten.
- `StoreSession` is in-memory behind a notifier; task 4.6 adds persistence
  without touching anything else.
- Tests use a fake dio adapter, so the suite needs no network and no new
  dependency. 22 tests pass, `flutter analyze` clean.

## Revised the plan after reading the design
- Payment is **native**, per the design: cash on delivery in v1, card and
  PayPal deferred. The webview handoff and its cart-adoption problem are gone,
  and Phase 6 is rewritten around a native checkout screen.
- **Dine-in dropped** — the design has a pickup/delivery toggle only, which
  also makes QR table ordering moot.
- Coupons, upsells, card and PayPal payment moved to **v2**.
- Wishlist (design screen 10) is **undecided** and not costed in any phase.
- `designs/` is gitignored, along with `.DS_Store`.

## Task 1.1 — Flutter foundations: architecture, routing, folder layout
Branch `feat/app-foundations`

- **Riverpod** (`flutter_riverpod` 3.3.2) for state and DI, no code generation.
  Chosen because provider overrides are the cheapest way to inject fakes in
  widget tests, and because it covers DI and state in one tool.
- **`go_router`** 17.5.0 with `StatefulShellRoute.indexedStack`, so each
  top-level tab keeps its own stack and scroll position. The router is a
  provider, not a global, so Phase 3 can add an auth redirect without
  restructuring.
- **`dio`** 5.11.1, picked for its interceptor model — task 1.2 needs to
  capture and replay the Store API's `Nonce` and `Cart-Token` headers.
- Feature-first layout under `lib/src/{core,features}`; four placeholder
  screens (Menu, Cart, Orders, Account) so routing is wired and testable
  before their phases land.
- `AppConfig` reads the backend from `--dart-define=FOOD_MENU_BASE_URL`, with
  derived `wc/store/v1` and `fmp/v1` bases. Never defaults to `localhost`,
  which no emulator or device can reach.
- Interim Material 3 theme with a single seed colour, deliberately *not* brand
  values — task 1.3 replaces it from the supplied design.
- Replaced the stock counter `main.dart` and its widget test. 6 tests pass,
  `flutter analyze` clean.
- Navigation destinations are provisional pending the design.

## Task 0.2 — Display name, attribution guard, process docs
Branch `chore/project-setup`

- App display name set to **Food Menu** on both platforms
  (`android:label`, `CFBundleDisplayName`, `CFBundleName`).
- Added `.githooks/commit-msg`: rejects AI/assistant attribution in commit
  messages. Activated with `tool/setup_hooks.sh` (sets `core.hooksPath`).
- Stripped the attribution trailer that was in the initial commit (amended).
- Added `CLAUDE.md` with project facts and the standing working rules.
- Added this docs set: `PLAN.md`, `PROGRESS.md`, `FINDINGS.md`, `CONTEXT.md`.

## Task 0.1 — Flutter scaffold
Branch `main` (initial commit)

- `flutter create` with project name `food_menu`, platforms Android + iOS.
- Bundle ID / applicationId set to `com.foodmenu` on both platforms;
  Kotlin package moved to `com.foodmenu`.
- Folder renamed `food-menu` → `food_menu` to match the package name.
- Git initialised on `main`, remote `NxsHbb/food_menu_flutter`.
