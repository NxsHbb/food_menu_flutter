# Findings

Decisions, gotchas and anything learned that is not obvious from the code.

## A test fixture with a calendar date in it has a fuse on it

`sessionFor()` in `test/features/auth/fake_auth_repository.dart` built every
test's signed-in session from a pinned clock:

```dart
final now = DateTime(2026, 11, 5, 12);
// refreshExpiresAt: now.add(const Duration(days: 30))
```

That put the refresh token's expiry at **2026-12-05 12:00**, a real moment in
the calendar. On **2026-12-06** it had passed, and four tests in
`token_persistence_test.dart` began failing on a suite nobody had touched —
the last commit before it was documentation. The failures read as a broken
refresh (`0` requests made, a null session, `refresh()` answering false), but
nothing was broken: `AuthController` saw a dead refresh token, correctly
refused to spend it, and cleared the session. The fixture was the only thing
wrong, and it had been wrong since the day it was written.

**The fuse was 30 days long**, which is why it survived every run from task
3.x to 16.1 and then went off between two commits that changed no Dart at all.
`now` is `DateTime.now()` now, so the pair is always live; the tests that want
a dead one build it explicitly in `expiredRefresh()`, which already used a
relative clock and never failed.

The rule this leaves: **a fixture may pin a date only when the assertion is
about that date.** `auth_models_test.dart` keeps its own
`DateTime(2026, 11, 5, 12)` and is right to — it asserts that parsing puts the
expiry where the payload said, and never compares it to the wall clock.

## The free plugin's settings save destroys a pasted private key

`new_settings_response()` — the save the React settings UI posts to — ran
every value through `Fns::sanitize_recursive_array( wp_unslash( $value ) )`,
and that sanitizer **unslashes again** before `sanitize_text_field()`. Two
unslashes strip the backslash from every escape sequence in the value, so a
Firebase service account's `private_key`, which is one long run of `\n`,
arrives as:

```
-----BEGIN PRIVATE KEY-----nMIIEvQIBADANBgnkqhkiG9w0=n-----END PRIVATE KEY-----n
```

**Nothing reports this.** The JSON still parses, the three keys Pro checks for
are all present, so `AppPushSender::enabled()` answers true and the store
looks configured — and then `openssl_sign()` fails on a key with no line
breaks and every notification is dropped in silence. It was found by running a
realistic service account through the real handler before writing any UI, not
by reading the sanitizer.

`Fns::json_setting_keys()` now names the keys whose value is JSON
(`fmp_push_service_account`, extendable through `rt_fm_json_setting_keys`) and
those go through `Fns::sanitize_json_setting()` instead: one unslash, valid
JSON re-encoded, anything else kept as typed with markup stripped so the
screen can tell the admin what is wrong rather than storing nothing. Proven by
saving a real 2048-bit key through the handler and signing with what came back
out of the option.

### The old settings page is a separate hazard, and a much wider one
The pre-React page is still registered — hidden from the menu, reachable at
`edit.php?post_type=food-menu&page=food_menu_settings` — and its save
(`response()`) rebuilds the whole option from `Fns::fmpAllSettingsFields()`,
writing `''` for every registered key its own form does not render. That wipes
`fmp_push_service_account`, and equally everything else added since the React
UI: the pickup estimates, the checkout toggles, the tip settings. Its
`$preserve_keys` list exists for exactly this and has five entries. **Left
alone deliberately** — it is not a push defect, the fix is a condition change
affecting every setting in the plugin, and it deserves its own task rather
than riding along with 16.1.

## `InteractiveViewer` and `PageView` cannot share a horizontal drag

The obvious way to build a photo viewer — a `PageView` of
`InteractiveViewer`s — does not page. `InteractiveViewer` installs a
`ScaleGestureRecognizer`, which treats **one** pointer moving as a pan and
claims the gesture for it, so the drag never reaches the `PageView`
underneath.

**`panEnabled: false` is not the fix.** The recognizer is still registered and
still wins the arena; it simply ignores what it won, so the photo neither
pans nor pages. Measured both ways: on the handset the viewer opened and then
refused to swipe, and replacing the widget with a pass-through in a test made
the same drag page correctly. There is no `minPointers` on the widget, and
`panAxis` only constrains what it does after winning.

So the viewer's gestures are written out, as three recognizers that divide
the same pointers without colliding:

- a `ScaleGestureRecognizer` subclass that **rejects while fewer than two
  pointers are down**, so a one-finger drag is never claimed and the
  `PageView` keeps it — that is the whole trick;
- a `PanGestureRecognizer` **registered only while the photo is zoomed**,
  which is the only time a one-finger drag should move the photo;
- a double tap, to toggle fit and 2x.

### The test that passed against the broken widget
`tester.drag` delivers the whole movement as a single pointer event, and the
horizontal drag recognizer then wins the arena before the scale recognizer
has seen enough to contest it — so the first version of the regression test
passed against the widget that was visibly broken on the handset. A real
finger arrives as a stream of small moves. The test now drags in twelve steps
with a pump between each, and it fails against the broken widget, which is
the only reason to trust it.

## The live demo accepts media, and its library was nearly empty

Two facts about `radiustheme.net/demos/food-menu`, both found seeding task
15.2's galleries:

**It had six photographs.** `burger`, `pizza`, `rice`, `salad`, `shawarma`,
`steak` — shared across all sixteen products, with nothing for drinks or
desserts, which is why three dishes had no image at all. Any gallery built by
"reusing what is there" would have shown other dishes' food.

**Media writes are allowed.** `POST /wp/v2/media`, `DELETE /wp/v2/media/<id>`
and `PUT /wc/v3/products/<id>` all succeed with a `wp-login.php` cookie and a
`rest-nonce`. It is the **plugin zip deploy** and **order deletes** that are
refused there, not writes in general — a narrower rule than it looked.

**One trap signing in.** A bare `POST` to `wp-login.php` is answered **403**.
It wants the `wordpress_test_cookie` that a prior `GET` sets, and a browser
user agent; with both it signs in normally. `tool/seed/live_session.py` does
this and is the thing to copy for any future live seeding.

## A release APK does not build on a JDK below 21 — solved 2026-12-06

`flutter build apk --release` failed in `lintVitalAnalyzeRelease`, for
`url_launcher_android` and `webview_flutter_android` — not for app code:

```
Unexpected failure during lint analysis of UrlLauncher.java
Message: 'java.lang.Object java.util.List.removeLast()'
The crash seems to involve the detector `com.android.tools.lint.checks.CommentDetector`.
```

**The cause was the JDK Gradle ran on, and it was set outside the repo.**
`~/.gradle/gradle.properties` carried
`org.gradle.java.home=/Library/Java/JavaVirtualMachines/temurin-17.jdk/...`,
a machine-wide pin to Java 17. AGP 9.3.1 ships `lint-checks-32.3.1`, whose
classes are **Java 17 bytecode that calls `List.removeLast()`** — a
`SequencedCollection` method added in Java 21. Compiled against a 21 classpath,
targeted at 17, so it loads fine and then dies the moment the call is reached.
The real call site is `JavaDocParser.parseDataItem`, inside the IntelliJ
java-psi lint bundles; `CommentDetector` is only the detector that walked into
it, which is why the message blames a detector and the task blames a plugin.

**Measured both ways on the same task and the same code**, only the daemon JVM
changing: `:url_launcher_android:lintVitalAnalyzeRelease` fails on 17 and
passes on 21.

### Why the fix is a criteria file and not a property
`org.gradle.java.home` in `GRADLE_USER_HOME` is read **before** the project's
`gradle.properties`, so the repo cannot override a machine that pins a JDK —
the obvious fix does not work. **Daemon JVM criteria outranks both**:
`android/gradle/gradle-daemon-jvm.properties` with `toolchainVersion=21` was
honoured over the home pin, verified from a cold start with every daemon
stopped.

Gradle then **auto-provisioned** Eclipse Adoptium 21.0.7 into `~/.gradle/jdks/`
rather than using the Java 21 already on the machine inside Android Studio's
JBR — Gradle's detection does not look inside the app bundle. That is the
trade: a fresh clone and CI fix themselves, and pay a one-time JDK download on
the first Android build.

### The three fixes this entry used to propose were all wrong
Pinning a newer lint, upgrading AGP, and switching off `checkReleaseBuilds`
were listed here while the cause was still "a toolchain mismatch". Upgrading
AGP would have pulled a lint needing **newer** Java still; disabling
`checkReleaseBuilds` would have shipped releases with `lintVital` silently off,
which is the check that exists to catch what breaks only in release. Neither
touches the actual cause. Recorded because the diagnosis was right and the
remedies did not follow from it.

**`lintVital` runs for release variants only**, which is why every debug run
and the whole test suite were unaffected, and why nothing before task 15.1
needed a release APK to notice.

## The cart the app is holding is not the cart a signed-in API client sees

Three gateway orders in a row during task 15.1's sweep reported `items: 1`
afterwards while the totals climbed `$1.90`, `$3.80`, `$5.70`. Nothing was
wrong with the measurement: `items` counts **lines**, not quantity, and the
same dish ordered three times is one line of three. The totals were the honest
reading.

The useful half is why the residue accumulated at all. A request carrying
`Authorization: Bearer` resolves to the **WordPress customer**, whose cart is
persisted against the user, so every unemptied cart fed the next order. The
handset, signing in through the same account, had a **different** cart holding
one dish — because the app is a guest to the website and its `Cart-Token` is
the identity, not the customer. Two carts, one account, and only the token
tells them apart. Worth knowing before trusting a cart read from curl to say
anything about what the handset is showing.

## PayPal Standard has to be switched on before it can be measured

WooCommerce hides the legacy `paypal` gateway on any store that was not
already using it — `woocommerce_should_load_paypal_standard` — so it does not
appear in `wp wc payment_gateway list` and cannot be enabled through it
either. The way in is the option:

```sh
wp option patch update woocommerce_paypal_settings enabled yes
```

It then registers normally and can be ordered against. This is why task 15.1's
fifth class was measured on the local store and not on the live demo, where
only PPCP is enabled and settings writes are refused.

## The commonest failure on a phone was the one the app handled worst

`ApiException.from` mapped `DioExceptionType.unknown` to
`ApiFailure.unknown` with dio's own message. That reads like a tidy
catch-all. It is not: **dio reserves `connectionError` for a narrow set of
cases**, and a dropped Wi-Fi, a DNS failure, a server that is simply not
running and a failed TLS handshake all arrive as `unknown` wrapping a
`SocketException` or a `TlsException`.

Measured before the fix:

```
failure=ApiFailure.unknown  retryable=false
message="Something went wrong."
```

Two costs, and the second is the worse one. The customer read a generic
sentence instead of being told to check their connection — and
`isRetryable` was **false**, so every surface that offers a retry only for a
retryable failure offered none. For the single failure most likely to work on
a second tap.

The fix is one arm in one switch, matched on the wrapped error's **type**
rather than its message — the wording of a `SocketException` differs between
platforms and Dart versions, and a string match would quietly stop working.
It corrects the wording and the retry on every screen at once, because every
surface already keys off `failure` and `isRetryable`.

The lesson: a catch-all arm in a classifier is worth measuring rather than
reading. This one looked exhaustive and was the hot path.

## No connectivity package, and that is a decision rather than an omission

Task 11.1 named "connectivity loss", which usually means `connectivity_plus`
and a persistent offline banner. It was not added.

The classification fix above is what "connectivity loss" actually cost the
app: every screen now says *"Could not reach the server. Check your
connection."* and offers a retry. A banner would add a dependency, an Android
`ACCESS_NETWORK_STATE` permission for task 13.1 to audit, and a new way to be
wrong — the plugins report a captive portal as connected, so the banner would
be absent exactly when the customer most needs it.

Per-screen truth beats a global claim about the network. Worth revisiting if
a store asks for it, not worth adding unasked.

## What the error-path audit found already done

Recorded so a future hardening pass starts from here rather than re-checking:

- **Empty states exist** on the cart, the checkout's cart card, the menu, the
  orders list, the wishlist and the address book.
- **Retries exist** on the cart, the orders list and detail, the wishlist, the
  address book, the branch picker, the menu screen, the payment section, the
  fulfilment section, the reviews section and the checkout banner.
- **Timeouts are set**: 10s connect, 20s send and receive.
- The screens with no retry are the **form** screens — login, register, the
  password and email changes — where the retry is the button the customer is
  already looking at.

The two that were dead ends, and are no longer: the paginated **menu list**
screen, which a customer reaches by opening a category or searching, and the
**dish** screen, where a blip lost the dish they had picked.

## The checkout toggles answered their own open question, and the answer was the opposite of the obvious one

Task 10.2 carried an open dependency for three tasks: should the app honour
the `fmp_checkout_show_*` toggles unconditionally, or only when
`fmp_enable_custom_checkout` is on? The argument for unconditional was decent
— the app has one checkout and no template modes, and the plugin reads
`show_additional_info` that way already.

The settings screen settles it:

```jsx
{v('fmp_enable_custom_checkout') === 'on' && (
    … every show_* toggle …
)}
```

A store that never enabled the custom checkout **has never seen these
switches**. Their stored values are not decisions — and the defaults are:

| Toggle | Default |
|---|---|
| `show_order_type` | **off** |
| `show_your_location` | **off** |
| `show_tips` | **off** |
| `show_coupon` | off |
| `show_order_bumps` | off |
| `show_order_notes` | on |
| `show_shipping_address` | on |
| `show_additional_info` | on |

So honouring them unconditionally would have taken the pickup/delivery
switch, the branch card and the tip row away from **every store that never
opened that settings section** — which is most of them. Measured on the dev
site: turning the custom checkout on and touching nothing else already
returns `order_type: false, your_location: false, tips: false`.

The lesson is narrower than "read the defaults". It is that a setting's
meaning includes **whether the store could see it**: a value behind a
conditional in the admin UI is a default, not an answer, and treating it as
an answer inverts the store's intent.

## Three of the eight toggles are not honoured, each for its own reason

- **`show_additional_info`** already arrives as the fields' own `enabled`
  (task 8.2). It is also the one toggle the plugin itself never gated —
  `PickupDelivery` reads it directly rather than through the custom-checkout
  template, so it applies either way. Honouring it twice would be the bug.
- **`show_shipping_address`** hides a *separate* shipping card on the website
  while the billing fields in "your details" still collect an address. The
  app has **one** address card doing both jobs, so honouring it would leave a
  delivery order with nowhere to send the food. Deliberately app-owned.
- **`show_coupon` and `show_order_bumps`** govern coupons and order bumps,
  both v2. There is nothing in the app for them to hide.

## The texts are content, so they are not gated

`fmp_checkout_heading_text`, `fmp_checkout_terms_text` and
`fmp_checkout_place_order_text` are honoured **whatever** the custom checkout
is set to, unlike the toggles. A store that typed its terms meant them
whatever template renders them, and the alternative is the app continuing to
print its own sentence about an agreement the customer is being asked to
make.

Empty stays empty: the app keeps its own wording rather than drawing a blank
heading or an unlabelled button, and a whitespace-only setting counts as
empty — clearing a field in WordPress leaves a space behind often enough to
matter.

## Hiding the tip row does not remove a tip already on the cart

A store that switches `show_tips` off mid-session leaves a customer who had
already added one with the fee on the order and no control to remove it. The
website has the same shape — the tip lives in the session either way — and
inventing a "clear the tip when the row disappears" rule would be the app
making a decision about the customer's money that the store did not ask for.
Recorded as a known edge rather than fixed.

## What the second device pass found: two defects the tests had agreed to

8.9, 10.1 and 10.3 all shipped without a device pass, and running them on the
OnePlus against the dev site turned up two defects in merged work. Both were
**in code the tests covered** — the tests just agreed with the bug.

### The same sentence, printed twice

Submitting an empty review form showed *"Please write your review."* as the
text field's `errorText` **and** again in the warning banner underneath. The
sheet was setting both `_showErrors` (the field) and `_error` (the banner)
from one `_localProblem`.

Worse, `_localProblem` returned the **first** of two problems, so a missing
*rating* was reported under the text box — which is not where it is fixed.

The test that should have caught it asserted `findsWidgets`, which two
satisfies. It now asserts `findsOneWidget`, and there is a new test that
submits a blank form and expects one message under the stars, one under the
text box and nothing in the banner. The rule this leaves: **the banner is the
server's**, a field's own complaint belongs on the field, and `findsWidgets`
is the wrong matcher for anything that should appear once.

### A card that stopped halfway down the screen

With the image and the reviews hidden, the dish screen showed the card's
surface colour down to the end of its content and then the page colour
through to the add bar — a black void over a third of the screen.

The cause is that `_Body` sat in a `SliverToBoxAdapter`, which takes its
child's height and no more. It was invisible before 10.1 only because a dish
screen always had enough on it; a dish with no description and no add-ons
would have shown the same thing all along.

`SliverFillRemaining(hasScrollBody: false)` is the fix: at least the remaining
viewport, and still free to grow past it and scroll. Guarded by a structural
test, because the regression is someone swapping the sliver back.

### What the pass confirmed

Worth recording that the other three held up: the slot refusal came back as
the banner with the refreshed times and no order placed; the hidden sections
each disappeared with the close button and the heart surviving a hidden image;
and a review was written, held for moderation, and reported as pending with
the list deliberately not reloading. The rating meta was on the comment, which
is the half WooCommerce's own code would have skipped.

## Nothing in WooCommerce lets a customer write a review over REST

Reading is easy: `wc/store/v1/products/reviews` is public, returns only
approved reviews, and already carries the reviewer, the rating, the verified
flag, the store's own formatted date and avatar urls.

Writing has no door:

- The Store API's review route registers **one** method,
  `WP_REST_Server::READABLE`. There is no create.
- WooCommerce's own `wc/v3/products/reviews` *can* create one, but
  `wc_rest_check_product_reviews_permissions( 'create' )` maps `create` to
  **`edit_products`** — a shop manager capability. A customer has it on no
  store.

So `POST /fmp/v1/app/products/{id}/reviews` exists. The plan had task 10.3 as
`app`; it is `pro + app`.

## Three of WooCommerce's own review rules do not work outside its comment form

All three had to be re-implemented in the route, and the reason is the same
each time — they read `$_POST`, which a REST request does not have:

| Rule | Where | Why it cannot be reused |
|---|---|---|
| Verified owners only | `validate_product_review_verified_owners()` | On `pre_comment_on_post`, which `wp_new_comment()` never fires — and it answers with **`wp_die()`** |
| A rating is required | `check_comment_rating()` | Guards on `isset( $_POST['rating'] )`, and also `wp_die()`s |
| Store the rating | `add_comment_rating()` | Reads `$_POST['rating']`, so a programmatic insert saves **no rating at all** |

The two `wp_die()`s are the part worth remembering: they are not merely
unreachable over REST, they would be actively wrong if they were reached,
because `wp_die()` in a REST request produces an HTML page where a client
expects JSON.

What is **not** re-implemented is approval. `wp_new_comment()` runs
WordPress's own moderation, duplicate and flood checks, and the route reports
the answer it reached rather than second-guessing it.

## The rating has to be stored after the count has already been updated

`WC_Comments::clear_transients()` runs off `wp_update_comment_count`, which
`wp_new_comment()` fires while inserting. The rating meta can only be added
*after* the comment exists — so by the time it does, the transients have
already been cleared, without it.

The dish therefore keeps the average it had until something else touches it.
The route calls `WC_Comments::clear_transients()` itself, after writing the
meta. Measured: a 5-star review on a dish at 4.67 moved it only once that
second call was there.

## A customer's first review is held, and the app has to say which

`comment_previously_approved` defaults to `1`: a commenter with no approved
comment yet is **held for moderation**. On the dev site, with
`comment_moderation` off and that on, the very first review from a customer
came back unapproved.

That is why the route answers `status: 'approved' | 'pending'` and the app
reads it rather than assuming. Both wrong answers are bad in different ways:
showing the review in the list would tell the customer it is public when
nobody else can see it, and showing nothing would look like the app had lost
it. So a pending review gets the store's sentence and **no list reload** — the
read endpoint cannot see it, so reloading would show it missing from the list
the customer was just told it would join.

## `product_id` on the reviews route is a comma-separated string, not an array

```php
$params['product_id'] = array(
    'type'              => 'string',
    'sanitize_callback' => 'wp_parse_id_list',
```

Its description says "specific product IDs", plural, which invites a JSON
array. An array fails `rest_validate_request_arg` and the whole request comes
back **400** — which reads like a server fault and is not one. Cost one
confused probe, where a 400 carrying a three-key error object looked at a
glance like three rows of data.

## Repeat reviews are allowed, because the website allows them

Nothing in WooCommerce or either plugin stops a customer reviewing the same
dish twice. The route does not either. Refusing a second one would be a store
policy this project invented, and inventing policy is the thing every other
decision here has avoided.

## A Riverpod 3 family notifier takes its argument in the constructor

`FamilyAsyncNotifier<State, Arg>` with `build(Arg arg)` is the Riverpod 2
shape and does not compile here. In 3.x the family's create function is
`NotifierT Function(ArgT arg)`, so the notifier extends the plain
`AsyncNotifier<State>`, takes the argument as a constructor parameter and
overrides `build()` with no parameters. `ReviewsController` is the first
family notifier in this app, hence worth writing down.

Also: an `AsyncNotifierProvider` **retries on error by default**. The reviews
section's "could not be loaded" state never appeared in a test until
`retry: (_, _) => null` was added — the same line the menu list and order
types already carry, for the same reason.

## `hide_options` is one setting, not eight, and hiding the price hides the Add button

The plan called these "the detail page's eight `hide_*` toggles". There is no
`hide_image` or `hide_price` anywhere. There is **one** setting,
`hide_options`, an array of section names — `image`, `price`, `summery`,
`taxonomy`, `description`, `ingredient`, `nutrition`, `reviews` — with free
contributing the first two and Pro filtering in the rest through
`tlp_fm_hidden_field_option`.

The part worth knowing is what `price` does:

```php
// ActionHooks::fmp_summery_price(), Pro
if ( ! in_array( 'price', $hiddenOptions ) && ! $is_unavailable ) {
    if ( $post->post_type == 'product' && TLPFoodMenu()->isWcActive() ) {
        woocommerce_template_single_price();
        echo '<div class="wc-add-to-cart fmp-qv-add-to-cart">';
        woocommerce_template_single_add_to_cart();
```

The price and the add-to-cart button are inside **one** condition. A store
hiding the price on the website gets no way to order the dish from that page
either — it becomes a showcase entry. So the app hides its add bar with the
price. Honouring half of it would leave an Add bar pricing a line the screen
refuses to name.

The app's card-level quick-add `+` stays live, because `hide_options` is a
*detail page* setting and the website's own cards are governed by
`fmp_item_fields` instead. The website has that same asymmetry.

## `_ingredient_status` is a different post type's switch, and reading it would hide real data

`FilterHooks::default_tabs()` gates the website's Ingredients and Nutrition
tabs on `_ingredient_status` and `_nutrition_status`, which reads exactly like
the per-dish switch the app should honour. It is not.

Those two metas are written in one place — `PostMeta::save()`, through
`Fns::singleFoodMetaFields()` — and that method returns early unless
`TLPFoodMenu()->post_type === $post->post_type`. They only ever exist on the
plugin's own `fmp_food_menu` posts. Task 2.7 put ingredients and nutrition on
WooCommerce **products**, through `ProductFoodData`'s own metabox, which has
no such switch. Confirmed on the dev site: every product reads `''` for both.

So gating the app's payload on them would hide every row a store deliberately
entered. The app reads the data and the store-level `hide_options`, and
nothing else.

**The flip side is a website bug we are leaving alone.** On a product, those
metas are always absent, so `default_tabs()` never adds the Ingredients or
Nutrition tab — 2.7's data is unreachable in the website's own quick-view
popup. Fixing it means changing what the website renders, which is the line
this project does not cross. Worth reporting to the vendor separately.

## The `summery` toggle has no surface on the app's dish screen

The website draws the excerpt in the summary area and the full content in a
tab, so `summery` and `description` hide two different things. The app's dish
screen draws **one** text block, from `Product.description` — the full one.
`shortDescription` is used in exactly one place in the whole app, `DishRow` on
the menu list, and that row's fields are governed by `fmp_item_fields`, a
different setting at a different scope.

So `summary` is published, carried onto `DishSections`, and acted on by
nothing. Recorded rather than dropped, per the plan's own instruction for
10.2: a toggle the app cannot honour should look deliberate, not unnoticed.

## The hero holds the only way off the dish screen

Hiding the image is not `if (sections.image)` around `_Hero`. That 300px box
also carries the close button and the wishlist heart, so dropping it strands
the customer on a screen with no back affordance — the detail screen is
pushed outside the tab shell, so there is no bottom bar either.

The website's answer is to widen the summary to full width
(`fmp_before_summery()` swaps `fmp-col-md-7` for `fmp-col-md-12`). The app's
is a short padded row keeping the two controls and dropping the photo, the
scrim and the height. There is a test for it, because "hidden image" and
"unreachable screen" are one line apart.

## A setting whose help text describes behaviour the plugin does not have

`hide_options`' own description reads: *"When the description is disabled, the
short description will automatically display the complete content of the
description to ensure no information is lost."*

Nothing implements it. `description` is read in exactly one place —
`FilterHooks::default_tabs():299` — and all it does is drop the tab. There is
no `get_the_excerpt` or `the_excerpt` filter in either plugin, and
`fmp_summery()` calls `the_excerpt()` plainly.

The app follows the **code**, not the help text: hiding the description hides
the description. Promoting the content into the summary slot would make the
app do something the website does not, which is the opposite of what honouring
a store's settings means.

## The ASAP row's value is the empty string, which nearly broke every ASAP order

`SlotsApi::asap_entry()` returns `'value' => ''`. That is deliberate and
correct — the web checkout submits an empty `fmp_{type}_time` for "as soon as
possible", and the slot list hands the app the string to submit rather than
one to build.

Task 8.9's first draft refused an empty time as `slot_missing_time` before it
reached the list, which would have refused **every ASAP order on every
store**, the common case on a store that never configured slots. Caught by
probing the dev site rather than by reading: the read path's first slot came
back `value=''  available=true`, which is the thing itself.

The rule it leaves behind: an empty time is not a missing one. The lookup
decides. A store offering ASAP has a row whose value is `''` and it matches;
a store not offering it has no such row and `''` falls through to the refusal.
So the check belongs **after** `find_slot()`, never before it, and the
distinction between "missing" and "no longer offered" is which of the two the
submitted string was.

## A presence check for the Store API, written and never hooked

`CheckoutPickupDelivery::validate_checkout_data()` refuses a Store API order
with no date, or no time where the store asks for one. It throws a proper
`RouteException`, its docblock says "Validate pickup/delivery data during
Store API checkout" — and `grep` finds exactly one occurrence of its name in
the plugin: its own declaration. Nothing hooks it. The only `add_action` in
that file is for a stylesheet.

Worth recording for two reasons. It is part of why this gap read as covered:
the code exists, it is on the right class, and it names the right path. And it
is a presence check, not a validity check — it would never have caught a slot
that filled, a dish sold out of it, or a time that passed. Task 8.9 does the
presence check too, inside `validate_choice()`, so the behaviour that was
intended here now happens for app orders. The dead method is left alone: it is
the website's, wiring it would change the block checkout, and that is the line
this project does not cross.

## A slot refusal is classified before the cart arm, and the order matters

`CheckoutFailure._kindOf()` matches `slot_` before `cart_item`. The reason is
that a slot refusal can name a dish — *"Only 1 of Short Rib left for this
slot"* comes from `blocked_products()` — so it reads like a cart problem and
is not one. The dish is orderable an hour later. Sending the customer to the
summary to fix it would be advice that cannot be followed.

The same argument is why a slot refusal re-reads the **slot list** and
deliberately does not re-read the cart: the cart is right, and reloading it
would throw away the summary the customer is looking at for nothing.

## `is_enabled()` defaults dine-in to on, and `PickupDelivery` does not

`AppSchedules::is_enabled()` is `'on' === ( $settings["enable_{$type}"] ?? 'on' )`
— absent means enabled, for every type. `PickupDelivery::init()` reads the
same settings as `?? 'on'` for pickup and delivery but `?? ''` for dine-in, so
on a store that has never opened the settings screen the website treats
dine-in as **off** and `/app/order-types` reports it **on**.

Spotted while probing 8.9 and **not fixed**: it would change what
`/app/order-types` publishes, which is task 5.1's contract and not this task's
subject, and the app asks for pickup and delivery only so nothing downstream
reads the dine-in answer today. It matters for the open question about a store
that enables dine-in alone — the answer will have to settle this first.

## A slot is guarded three times, and never for the app

The store's slot rules are enforced in `PickupDelivery::init()`, gated by
`fmp_enable_order_slot_limits`:

| Guard | Hook | Fires for an app order? |
|---|---|---|
| The slot itself — open day, not past, within schedule | `woocommerce_checkout_process` | No |
| Per-product cap, at order creation | `woocommerce_checkout_create_order` | No |
| Per-product cap, on the cart | `woocommerce_check_cart_items` | Yes, but reads nothing |

The first two are fired by `WC_Checkout` and by nothing else — confirmed in
WooCommerce's own source, `includes/class-wc-checkout.php:487` and `:1392`.
The Store API has no equivalent and never calls them, so for an app order
those two functions are dead code.

The third one *does* fire. `StoreApi\Utilities\CartController::validate_cart()`
calls it and then runs `NoticeHandler::convert_notices_to_wp_errors()`, so a
`wc_add_notice` raised inside it comes back as a 409. The wiring the fix needs
is already there.

What kills it is one function. `PickupDelivery::get_selected_slot()` reads:

```php
$_POST['fmp_order_time_type']
$_POST["fmp_{$order_type}_date"]
$_POST["fmp_{$order_type}_time"]
$_COOKIE['fmp_location_id']
```

An app request carries the order type and the slot in the checkout body, under
`extensions['food-menu-pro']`, and the branch in `X-FMP-Branch`. None of it
lands in `$_POST` or in a cookie. So `$slot['date']` is empty,
`check_product_limits()` returns `[]` on its first line, and all three callers
report success.

**The app's own protection is read-time only.** `SlotsApi::product_caps()`
reads `_fmp_order_limit_per_slot` and `shape_slot()` marks a slot full while
the list is being built. That is correct at the moment of the request and
never again — it is the slot list telling the truth, not the order being
refused. Between the list and the tap, the slot can fill, the cap can be
taken, the time can pass.

This is the third time the same shape has cost us something: 5.5 (the menu
query), 8.6 (shipping), now this. The tell each time is a *rule* that lives in
a hook rather than in a setting, which is why neither the vendor-feature pass
nor the settings pass found it.

### Where to enforce it

`woocommerce_store_api_checkout_update_order_from_request`. Pro already handles
it — that is where the slot meta is saved from the extensions — so the request
is in hand. It fires from `CheckoutTrait::update_order_from_request()`, which
runs **before payment**: the comment on the next hook along,
`woocommerce_store_api_checkout_order_processed`, says so outright ("The action
runs before payment is processed"). So a refusal there costs the customer
nothing.

Gated on `X-FMP-App`, for 9.3's reason: the website's block checkout goes
through the same route and has the same hole, and closing it for everyone would
change what live stores accept.

## The app writes its own terms, where the store wrote theirs

`fmp_checkout_terms_text` is a store setting, read by
`CheckoutFns::get_terms_text()` and rendered on the website's checkout. The app
does not read it — but it is not blank there either.
`checkout_screen.dart`'s `_Terms` widget prints:

> By placing your order you agree to our Terms & Conditions and Privacy Policy.

Hard-coded, in the exact spot the setting is for. A missing field shows up as
an empty space and gets noticed; this shows up as a sentence the store never
wrote and never agreed to, about an agreement the customer is being asked to
make. `fmp_checkout_heading_text` and `fmp_checkout_place_order_text` are the
same group and the same omission, with nothing legal riding on them.

Worth separating from the "the app owns its own look" question. A colour is
appearance. Terms are content.

## The `show_*` toggles are gated, and the app has no such gate

Every `fmp_checkout_show_*` setting is read through
`CheckoutFns::get_checkout_settings()`, and each consumer — `show_coupon()`,
`show_your_location()`, `show_order_type()` — is reached only when
`is_custom_checkout_active()` is true, which needs `fmp_enable_custom_checkout`
on *and* a checkout page. They configure the plugin's own checkout template,
not WooCommerce's.

The app has one checkout and no template modes, so "respect the toggles" does
not have an obvious meaning. Raised as an open dependency rather than decided
in passing, because either answer is defensible and the wrong one is only
visible on a customer's store.

## `allow_order_type_for` is a dead setting

It is rendered (`OptionsPro::generalSettingsPro()`), described to the store
("Delivery", "Pickup", "Both" or "None"), saved — and read by nothing. Grepping
both plugins for it, PHP and JS, returns four hits and all four are in
`OptionsPro.php` itself.

What actually decides availability is the per-type pair, `enable_pickup` and
`enable_delivery`, which is what `/app/order-types` already reads through
`AppSchedules::is_enabled()`. So the app is right and the website's own setting
screen is the misleading one.

It matters for one open question. "A store that enables only dine-in has no
order type in the app" was written partly around this field; the field cannot
put a store in that state, because it does nothing. `enable_dinein` alone can.

## What the second plugin audit cleared

Recorded so nobody pays for these twice:

- **Add-on min/max selection.** `AddonsApi` publishes `min_selection` and
  `max_selection`, `AppCartAddons` validates both server-side, and
  `product_addons.dart` uses them for the picker's floor and ceiling. The
  website's `validate_addon_selection_limits()` has no app-side gap.
- **The checkout extension contract.** Pro's schema declares nine fields;
  `OrderDraft._extension()` sends all nine, dine-in's three included as empty
  strings. Complete.
- **Whether a store asks for a time at all.** `enable_pickup_time` and
  `enable_delivery_time` are already published as `time_required` on
  `/app/order-types`.
- **`fmp_order_exclude_product_types`.** Reads customer-facing, is not:
  `FnsPro::get_excluded_product_types()` is called only by the inventory
  dashboard, the kitchen monitor, the reports API and the admin orders list.
  It scopes *staff views*, not ordering.
- **`_fmp_is_new` and `_fmp_slot_limit_exempt`.** Both order meta for staff
  screens, not dish meta. `SlotsApi` already honours the exemption.
- **Customer order cancellation.** Neither plugin offers it, so its absence
  from the app is not a parity gap. It would be a new feature, and a decision.

## `DishCard` is the one surface that does not decode entities
Found by seeding the dev store with a dish called *Chef’s Slow-Braised Short
Rib*. The menu grid draws it as **`Chef&#8217;s S…`**.

`plainText()` exists for exactly this and is used by `DishRow`,
`CartLineRow`, `ProductDetailScreen`, `AddonGroupCard`, `PromoBanner`,
`PaymentSection` and `CheckoutFailure`. `DishCard` does not import it, so the
one place a dish name is most often read is the one place it is rendered raw.

The model keeps names as the API sends them — `name: json['name']` in all four
`fromJson`s — which is the right call: decoding at the edge would make the
model lossy, and every other surface already decodes at the point of drawing.
So this is a missing call in one widget, not a model problem.

**Nothing in the seed data before this had an apostrophe in it**, which is why
eighteen dishes and a device pass never showed it. Task 8.8 fixed the same
class of bug on the order screen; this is the menu's copy of it.

**Fixed in task 9.2**, which was editing this widget anyway to add the
discount badge. One `plainText()` call and three widget tests.

## A tip is a fee, which is why it survives where the discount did not
Task 9.3 found the fixed discount lost at order creation: it filters
`woocommerce_calculated_total`, a **cart** total filter, and the Store API
rebuilds the order's total from its line items. The tip takes the other road.
`Tip::cart_calculate_fee_update()` calls `$cart->add_fee()` on
`woocommerce_cart_calculate_fees`, and a fee **is** a line item — so
`$order->calculate_totals()` adds it up like everything else.

Confirmed rather than assumed: an order placed with a 15% tip came out at
14.95 with a fee line reading `Tip(15%) = 1.95`. No `AppCartDiscount`-style
correction was needed.

**The difference is worth carrying forward.** When the plugin reaches the cart
through a *fee*, the app needs nothing. When it reaches the cart through a
*total filter*, the order will not see it.

## `cart/extensions` is the only door into the cart's session
The website writes the tip over `admin-ajax` `add_tip`, which is nonce-gated
and cookie-bound — closed to a token client. The obvious alternative, a plain
`fmp/v1/app/tip` route that sets `WC()->session`, is a trap: **the session the
app's cart uses is the one the `Cart-Token` header names**, and only the Store
API's own routes load it. A tip written from an `fmp/v1` route lands on a
different session and never reaches the cart.

So the tip goes through WooCommerce's own extension mechanism:
`woocommerce_store_api_register_update_callback()` with the plugin's namespace,
which the client calls as `POST wc/store/v1/cart/extensions`. It answers with
the whole cart, so the new total arrives in the same round trip.

### Registering it has the timing trap the codebase already documents
`woocommerce_blocks_loaded` has usually fired by the time Pro boots, so
`add_action` alone registers nothing and the namespace is simply absent —
`There is no such namespace registered`. `AppCartItemAddons`,
`AppProductStoreApi` and `PickupDelivery` all guard with `did_action()` first,
and this one now does too. Cost one round of "why is my extension not there".

## There are no preset tip amounts, because the plugin configures none
`allow_tip_for` says which *kinds* are allowed and `show_tip_form` says where
the form belongs. The amount is whatever the customer types — the website
renders a bare number input.

So the app offers none either. Drawing "10% / 15% / 20%" would be the app
inventing a store policy and then charging a customer for it, which is a
different thing from rendering what the store set up. The prompt is the
store's own `tip_heading_text`, defaulting to the same wording the website's
template falls back to rather than to an empty heading.

## Every `FilledButton` in this app is full width, by theme
`AppTheme` sets `minimumSize: Size.fromHeight(AppTokens.buttonHeight)`, and
`Size.fromHeight` means **infinite width**. That is right for the full-bleed
buttons the design is made of, and it means one cannot be put in a `Row`
without being told how wide to be — the failure is
`BoxConstraints forces an infinite width` from a `RenderPhysicalShape`, which
names neither the button nor the theme.

The tip row's "Add" sits in a `SizedBox`. Worth knowing before the next
side-by-side button.

## The promotion's schedule is its only switch
`fmp_menu_popup_duration` is an **end date**, and there is no enable flag
beside it: `SpecialMenu::render_special_menu_popup()` returns early when it is
empty or in the past. So a promotion runs itself and expires itself, and
"is it on" is a question about today's date.

The route reads it exactly that way rather than inventing an `enabled` setting
the admin screen does not have. It answers one `active` boolean instead of the
ingredients, because the question is really three — an end date, today, and
whether anything survived the branch filter — and a client asking them again
is how the two come to disagree.

### Scoped to the branch, which the website's popup is not
The chosen dishes are a settings **array**, not a query, so nothing filters
them. On the website that is only a cosmetic oddity. In the app it would be a
banner leading to a dish the customer's branch cannot make, so
`AppBranchScope::unserved()` — the free plugin's own rule, already shared with
the menu and the cart guard — is applied here too.

That is also why `active` can be false while `dishes` is non-empty on the
website's reading: the promotion is running, and nothing on it is available
*here*.

### Drawn as the carousel, not as the modal
The website interrupts with a popup. The design already has a banner band on
the landing screen, and a promotion that reaches the customer without blocking
them is the better of the two — so `fmp_menu_preset`,
`fmp_menu_close_behavior` and the modal's colour settings are read by nothing
in the app. They describe a modal this app does not have, and saying so is
better than pretending they were overlooked.

### Posts stay, as the lesser path
Task 2.5 built the carousel from WordPress posts to avoid touching the plugin,
then needed plugin code anyway for a tap target. The Special Menu now wins
where a store runs one, and posts remain the fallback for three reasons: a
store may already have published into that category, a post is still the only
way to run a banner that is not about one dish, and a store on an **older
plugin** gets a 404 from the new route — which must not cost it the carousel
it already had.

## The fixed discount is lost when a Store API order is created
Task 9.3 was planned as a missing explanation: the total drops and nothing
says why. The reverse is true, and it is a good deal worse.

`Discount::standard_discount_off()` filters **`woocommerce_calculated_total`**,
a *cart* total filter. The classic checkout survives it because
`WC_Checkout::create_order()` copies the cart's own figure onto the order —
`$order->set_total( WC()->cart->get_total( 'edit' ) )`. The Store API instead
calls **`$order->calculate_totals()`**, which re-adds line items, shipping,
fees and tax and knows nothing about a cart-level filter.

Measured on the dev store with "3 off orders over 25":

| | |
|---|---|
| Cart quotes the customer | **122.00** |
| Order is created at | **125.00** |
| Refused? | **No** |

**`expected_total` cannot catch it.** `Checkout::validate_order_totals()`
compares the figure the customer agreed to against
`$cart->get_total( 'edit' )` — the cart, which *is* correctly discounted. The
guard that exists for precisely this has nothing to see. Cash on delivery then
collects the larger number.

### The website's block checkout has the same bug, and keeps it
Only the classic checkout is correct. `CheckoutDiscount`, the plugin's Blocks
integration, is a **frontend script** registration — it draws the discount
message in the block cart and does nothing to any total.

Fixing it in `Discount` would correct the app and the website together and
remove a real overcharge from live sites. It would also change what every
existing store charges, silently, on a plugin update. That is not this
project's call, so the correction is gated on `X-FMP-App` and the website is
left exactly as it was. **Worth reporting upstream as its own bug.**

### `X-FMP-App`, because the Store API is not the app's private road
The branch and order-type headers carry a *choice*, which may not have been
made yet. This carries a fact, so it goes on every request unconditionally and
is the first interceptor in the chain. It exists because the website's own
block cart and checkout speak the same Store API, so "a Store API request" and
"an app request" are not the same thing — and every app-only plugin change
after this one will need the distinction too.

### Only ever downwards
The total is corrected only where the cart quoted **less** than the order
worked out. A correction in the other direction would mean charging more than
the customer agreed to, which is the thing being fixed rather than a thing to
do.

### The note is written twice, on purpose
`Discount::standard_message()` reads `fmp_discount_off` with `get_post_meta()`,
so the thank-you page and the admin order screen only show it if it is in post
meta — the plugin's own convention, not ours to change. The CRUD copy is the
one that is correct under HPOS, which the dev store has on, where an order's
meta lives in its own table. Writing one without the other loses either the
display or the correctness.

## A badge setting with two values, and no complaint about a third
`fmp_discount_badge_display` is `product_page` — the default — or
`everywhere`. Both of the website's badge paths test for exactly one of those
and return early otherwise:
`Discount::append_discount_badge_to_price()` on `'product_page' !== $display`,
and `render_discount_badge_script()` on `'everywhere' !== $display`. **A third
value therefore shows no badge anywhere**, silently.

Which is not hypothetical: the dev store had been seeded with `all`, a value
that looks right and does nothing. The same shape as the timed rules'
`action`, where only `show` and `hide` match — see `LOCAL_DEV.md`. Two
settings in this plugin now, both failing closed without a word.

So the payload reports an unrecognised value as `scope: none` rather than
guessing at an intent. **The app has to agree with the website, not improve on
it**: a store that is showing no badge on its own site should not find the app
showing one.

### Both phrasings come from the plugin
`check_discount_of_product()` answers two ways. With no flag it gives
`message` — "Discount 15%", the string the website's own badge prints. With a
flag it gives `percentage_offer` — "15% off", the plugin's compact form. Both
are published, and the app picks by the room it has: the short one in a card
corner, the full one on the dish screen.

Nothing composes `'$percentage% off'` in Dart. It would be the one
untranslatable string in an app whose every other word comes from the server,
and it would quietly disagree with the website for any store that has
translated the plugin.

## The discount never reached the price object, and the fix is one fold
The plugin's automatic discount reaches the website through
`woocommerce_get_price_html` and the cart through `woocommerce_add_cart_item`.
Neither touches the price object the Store API serves — there is no
`woocommerce_product_get_price` filter in either plugin — so `/products` quoted
1390 for *Double Smash* while the cart charged 1182, with nothing in between to
explain it.

### Matched on the parent, priced from the item
That is what the cart does. `FrontendCartAction::price_calculate()` passes
`$cart_data['product_id']` — the **parent** for a variation — while the price it
discounts is `$cart_item_data['data']->get_price( 'edit' )`, the variation's
own. The rule could not match a variation anyway:
`Discount::check_discount_of_product()` tests `in_array( $id, fmp_include_menu )`
and then `get_the_terms( $id, 'product_cat' )`, and a variation carries no
`product_cat` terms at all.

**The free engine is the only engine.** `FnsPro::discount_price()` is a
one-line pass-through to `Fns::discount_price()`, and the free
`apply_discount_to_cart_item()` steps aside when Pro is active so Pro's
`FrontendCartAction` can price the line including add-ons. Pro's own
`Discount` is a different feature entirely — `woocommerce_calculated_total`, a
whole-cart deduction, which is 9.3's `fmp_discount_off`, not this.

### `was` is the sale price, not the regular price
*Crispy Chicken Burger* is 11.25 reduced to 9.75 by a WooCommerce sale, then
15% off by the plugin: charged **8.29**, struck **9.75**. The 11.25 was already
crossed out before this discount existed, and striking it would claim a saving
of 2.96 when the customer is actually saving 1.46 against the price they would
otherwise have paid.

Verified against the live store rather than reasoned about: `was` came back
equal to `prices.price` for all three burgers (975, 1390, 1050), so the two
numbers cannot drift apart, and the charged 1182 is the number the cart had
already been charging.

### Folded into the Store API's own prices, not drawn as a third price
`Product._applyMenuDiscount()` overwrites `price` and `regularPrice` with the
plugin's pair. A card, a row and the detail screen already know how to put a
struck price beside a charged one, because a WooCommerce sale needs exactly
that — all three were right at once, with **no widget changed**, and
`isDiscounted` kept meaning what it meant.

Both amounts or neither. A charged price with nothing to strike through is a
price cut nobody can see; a struck price with nothing charged is a dish with no
price at all.

## A showcase menu is the default, so the missing gate was the common case
Food Menu runs in one of two modes. `online_ordering` makes dishes WooCommerce
products with a cart and a checkout; `food_menu_post` is a menu built on the
plugin's own post type, with neither. Every ordering controller in both plugins
opens the same way —

```php
$fm_type = $this->options['fm_food_menu_type'] ?? 'food_menu_post';
if ( TLPFoodMenu()->isWcActive() && 'online_ordering' === $fm_type ) {
```

— and the `fmp/v1/app` namespace was the one place that did not.

**The `?? 'food_menu_post'` is the part that matters.** The default is the
showcase, not the shop, so this was not an exotic misconfiguration: it was
every store that had installed the plugin and not yet been through the settings
screen. The app would offer them a cart.

### Nine routes refuse, and the account routes do not
`AppApiFns::check_ordering()` returns `fmp_ordering_disabled` with a 403, in
the shape `check_transport()` already established. It guards order-types,
slots, payment-methods, checkout-fields, add-ons, orders, the single order,
tracking and reorder. `me`, `wishlist`, `address-fields`, auth and account
security answer as before, because none of them is about placing an order.

Measured with the dev store flipped to `food_menu_post`:

| Route | Answer |
|---|---|
| `/app/order-types`, `/app/slots`, `/app/payment-methods`, `/app/checkout-fields` | 403 `fmp_ordering_disabled` |
| `/app/orders` signed in | 403 `fmp_ordering_disabled` |
| `/app/orders` signed out | 401 `fmp_app_not_authenticated` first |
| `/app/me`, `/app/wishlist` | 200, unchanged |

Auth running first is the permission callback doing its job before the body,
and it is the right order: *who are you* before *what is this store*.

### The Store API checkout is deliberately left open
It would be the obvious place to stop an order dead, and it is the wrong one.
`POST wc/store/v1/checkout` is **WooCommerce's own route**, the one the
website's block checkout posts to. A store can run Food Menu as a showcase and
still sell its WooCommerce products through WooCommerce's own pages; refusing
that route would break those sites. The app's own routes refuse, the app will
not draw a checkout, and that is as far as this goes.

## The app learns it from a refusal it was already going to receive
No new route for "can this store be ordered from". `orderTypesProvider` is
already fetched at launch — `cartRepositoryProvider` watches the resolved order
type, which task 8.6 made a dependency of the cart — so the answer is in hand
before the menu finishes drawing, for no extra round trip.

`orderingDisabledProvider` is therefore derived from that call's **error code**,
and only from that one code. Any other failure is false: a store that cannot be
reached is not a store that has switched ordering off, and telling a customer
the restaurant is closed because their train went into a tunnel is worse than
showing them the error.

### What replaces the menu, and why the whole menu
Everything below the header is about ordering, so on a showcase store none of
it is drawn — not the chips, not the banners, not the grid. The alternative was
leaving the dishes up with a dead "Add", which is the pattern tasks 4.7 and 8.3
were both opened to remove.

The panel is written for a **customer**, not an administrator: it does not
mention a setting, a plugin or a mode, because the person reading it can change
none of them and did not ask. It tells them to call or drop in.

## The cart bar sat on top of the explanation, offering $13.00
Found on the device, not in a test, and the test came after.

A real showcase store never fills a cart, so this looked impossible. A store
that **switches into** showcase mode does not: its customers are still holding
whatever they had, the `Cart-Token` survives in secure storage, and the first
launch after the switch drew the panel correctly with the floating bar over it
inviting a tap towards a checkout that could only refuse.

`CartBar` and `cartBarInsetProvider` now both ask. The Cart **tab** is left
reachable on purpose — a customer who has a cart should be able to look at it
and empty it — and the checkout behind it blocks with its own wording.

### Watching a network-backed provider from a widget costs three test files
`CartBar` had no provider dependency that reached the network, and
`orderingDisabledProvider` does. Three suites — `cart_bar_test`,
`cart_screen_test` and `widget_test` — began firing the real order-types
request and failing on *"A Timer is still pending even after the widget tree
was disposed"*, which names the timeout rather than the cause. They pin the
provider now. Worth knowing before adding the next such watch: the failure
does not mention the provider, the widget or the request.

## The website charges a pickup order for delivery too, and we left it alone
Task 8.6 was planned as an app bug. It is not: **neither plugin has any
order-type-aware shipping logic at all.** No `woocommerce_cart_needs_shipping`
filter, no `woocommerce_package_rates`, no `local_pickup` handling, and the
order type is read from `$_POST['fmp_order_time_type']` in
`PickupDelivery::pickup_delivery_form_validation()` — at checkout, long after
WooCommerce has priced the cart. A pickup order on a store with a shipping zone
is charged on the website exactly as it was in the app.

**Fixing it for everyone would change the website**, silently, on a plugin
update: every store that has lived with the fee would see its pickup totals
drop. That is the one thing plugin work here does not do. So the filter is
gated on a header **only the app sends**, and the website keeps its behaviour.
Worth reporting upstream as a website bug; not worth fixing from here.

### Why `needs_shipping` and not the rates
Filtering `woocommerce_package_rates` to nothing leaves `needs_shipping` true,
and the Store API then **refuses the order** for having no shipping method
selected — `OrderController::validate_selected_shipping_methods()`. Answering
`needs_shipping` false instead makes `WC_Cart::calculate_shipping()` reset the
total to zero and return early, and switches off shipping address validation
with it. That is also what WooCommerce already does for a cart of
downloadables, so it is a path the Store API is used to.

Measured on the dev store, same cart, same selected $9.95 express rate:

| Request | `needs_shipping` | `total_shipping` | total |
|---|---|---|---|
| no header (the website's path) | true | 995 | 1785 |
| `X-FMP-Order-Type: pickup` | false | null | 790 |
| `X-FMP-Order-Type: delivery` | true | 995 | 1785 |

The placed order carried it through: `get_shipping_total()` 0 and **no shipping
line items at all**, rather than a zero-cost line.

## A header the cart does not depend on is a header that arrives too late
The first attempt put this in a dio `Interceptor`, next to `X-FMP-Branch`. It
was wrong twice over, and the second one is the lesson.

**It deadlocked the app.** The interceptor read `resolvedOrderTypeProvider`,
which builds `orderTypesProvider`, which is itself an HTTP call *through that
interceptor*. Dart caught half of it at compile time — `top_level_cycle` across
five providers, because the inference runs dio → fulfilment → repository → dio
— and a type annotation silenced that. At runtime the app simply stopped: zero
requests reached the server, the menu spun forever, and nothing was logged. An
interceptor is the wrong place for anything the app has to *fetch*.

**And even working, it would have been invisible.** An interceptor changes what
the next request carries; it does not cause one. Switching to pickup would have
left the customer looking at a total still holding the delivery fee until some
unrelated thing touched the cart. The fee is *in the response*, so the thing
that needs the header is the **cart**, not the transport:

- `CartRepository` takes the order type and sets the header on all five routes.
  Every one of them answers with the totals, so leaving it off `update-item`
  would put the fee back the moment a quantity changed.
- `cartRepositoryProvider` watches `resolvedOrderTypeProvider`, and
  `CartController.build()` **watches** the repository rather than reading it.
  The type changing therefore re-reads the cart, which is the whole point.
- `CheckoutRepository` sets it from **`draft.type`**, not from a provider: the
  order is created from the cart during that request, and the draft is what the
  customer actually agreed to.

The branch header can be an interceptor because the branch comes from storage.
This one cannot, because it comes from the server.

## A pickup order still records a shipping address, and the client cannot stop it
The plan's heading for 8.6 — "a pickup order sends a delivery address" — turned
out to be unfixable from the app, and not worth fixing anyway.

The app never calls `cart/update-customer`; the customer's WooCommerce shipping
address is the one the address book mirrors there (an agreed decision from
Phase 3). `OrderController::update_addresses_from_cart()` reads **that**, not
the checkout body. Proven by sending a deliberately empty `shipping_address` on
a pickup order: the order came back with `12 Market St` anyway, from the
profile.

So the three options were to send the address (status quo), send it empty
(changes nothing, and would fail validation on a store whose Pro half is older
than this change), or omit it (same, plus it can go stale). It still sends it.
**The charge was the bug; the address is cosmetic and matches the website.**

### The fix degrades safely on a store without it
Worth stating because the live demo site runs the **released** Pro: the app
sends the header, nothing reads it, `needs_shipping` stays true and the pickup
total keeps the fee — exactly today's behaviour, not a failure. Nothing in the
app depends on the header being honoured.

## A pickup order is still charged for delivery — confirmed, and it is 8.6's
Seeding the dev store's first shipping zone for task 8.5 made task 8.6
reproducible, and it reproduces immediately: choose Express delivery at
$9.95, switch the order type to **Pickup**, and the total stays $22.95. The
Delivery method section disappears, correctly, and the fee it chose does not.

Nothing tells the cart the order is being collected. The Store API prices
shipping from the customer's shipping address, which the app sets at checkout
for both types — and the rate stays selected on the cart in the meantime. The
store also has no `local_pickup` method, so WooCommerce has nothing to switch
to that costs nothing.

Not fixed here: it is task 8.6's, and the fix is a decision between telling
the cart the destination has changed and not sending a shipping address on a
pickup order at all. Written down with its reproduction so 8.6 starts from
evidence rather than from the plan's guess.

## `last_date: null` means today only, and the route does not enforce it
`/app/slots` sends `last_date` only when `fmp_preorder_max_days` is above
zero. A store that has never switched pre-ordering on sends null, and the
website's own picker then offers the earliest fulfillable date and nothing
else — "zero means today only, which is the default and not an omission", as
the order-types route puts it.

The route's own date check reads it the other way:

```php
if ( null !== $last && $date > $last ) {
    return 'after_last_date';
}
```

With `$last` null there is no upper bound, so a crafted request can ask for a
date six months out and get slots for it. The app does not rely on that: the
date strip is built from the range, and a store with no `last_date` gets one
date.

Left as it is, deliberately and for the same reason task 8.2 left required
checkout fields unvalidated: tightening it changes what the **website's** own
block checkout accepts, which is not the app's call. Raised as an open
dependency rather than fixed quietly.

## The website already writes the words for a timed dish
`get_schedule_text_for_product()` composes "Unavailable", "Will be Available:
8:00 am – 11:00 am" and "Will be Unavailable: …" for the badge the storefront
paints, translated and in the store's own date and time formats. The app
publishes that string rather than its own, so the two can never word the same
rule differently — the same reason the add-ons route calls
`FrontendPAddon::addon_lists()` instead of reading the meta.

What the app does **not** take from it is the bare "Available". The text falls
back to that for a dish no rule covers, which on a normal menu would be a
label on every card and information about none, so the route drops it by
comparing against the same translated literal.

## `$moment` was undefined in the plugin's own rule matcher
`find_matched_rule_for_product()` passed `$moment` to `is_rule_unavailable()`.
The method has no such parameter, so PHP 8 emitted a warning and passed null
on every call — which happens to be the "now" the branch above it asks for, so
the behaviour was accidentally correct and nobody noticed.

It was noticed from the app, because a warning printed mid-response made the
Store API's JSON unparseable and the menu would not load at all on a site with
`display_errors` on. Fixed by using the default, which is exactly what PHP was
already doing.

The lesson is narrower than "run with WP_DEBUG": **a REST payload is the one
place a harmless PHP notice is not harmless**, because it lands inside the
response body rather than beside it.

## Add-ons and variable dishes are mutually exclusive, in three places
The website never renders add-ons on a variable product, and
`AppCartAddons::add_to_cart_data()` says so in as many words — it returns
early for one, so no `fmp_addons` is built and no `fmp_addon_selection` is
recorded. Two other places had not been told:

- **`/app/products/{id}/addons` published them anyway.** Build Your Pizza
  offered a Cutlery group the cart then dropped without a word. A customer
  answered a question that could not reach the order.
- **`AppReorderApi::line()` asked the parent whether the dish takes choices.**
  With no recorded selection and a parent carrying a global group, every
  variable order was refused `choices_not_recorded` — including one the app
  itself had placed a minute earlier.

Both now apply the same rule as the cart. The test for it is not a unit test:
order a variable dish on a store with a global add-on group, then reorder it.

## Internal line meta is only hidden if you let WooCommerce hide it
`get_formatted_meta_data( '', true )` looks like "give me everything, I will
pick" and is, which is why the order screen showed the customer
`_addons_price` and the raw `_fmp_addon_selection` JSON. Both are
underscore-prefixed, which is the whole convention for "not for display".

Calling it with **no arguments** does three jobs at once:

- drops underscore-prefixed meta — the internal keys,
- drops an attribute already spelled out in a variation's name, which is what
  printed `Medium` under "Build Your Pizza – Medium",
- resolves `display_key` through `wc_attribute_label`.

And `wp_strip_all_tags` is not enough on its own: the value carries a price as
`woocommerce-Price-amount` markup, and stripping it leaves `&#036;2.50`.
`wp_specialchars_decode` does not help — it knows five named entities and this
one is numeric. `html_entity_decode( …, ENT_QUOTES, 'UTF-8' )` does. Safe
here because the app draws the string as text and never as markup.

## The timeline now uses the phone's clock, reversing task 7.3
7.3 rendered each stage's time server-side, on the restaurant's clock, arguing
that "ready at 9:33 pm" only means something in the kitchen. A device
disproved it: the dev store keeps its books in UTC — as a great many
WordPress sites do, since nobody changes the default — so one screen showed a
header reading `Today, 2:52 PM` above a timeline reading
`November 11, 2026 at 8:52 am`, for the same order, neither labelled.

The app now draws `at_utc` through `relativeDateTime`, like every other date
in the app, and keeps the server's `at` string as the fallback for a payload
that carries no instant. The store's clock is still the right idea for a
*store* that has set its time zone; it is not worth a contradiction on the
screen for every store that has not.

## Five tasks without a device pass cost six defects
7.2, 7.3, 7.4, 8.1 and 8.2 all shipped green — analyzer, 822 tests — and
every one of the defects above survived that. The suite could not have caught
them: three were plugin payload decisions no Dart test sees, and the other
three needed a real order, a real store time zone and a real variable dish on
screen at once.

The practical rule: **a task that changes what a customer sees is not done
until it has been run.** When the phone is unavailable, say so in
`PROGRESS.md` — that is what made this sweep possible — and clear the backlog
at the first opportunity rather than letting it reach five.

## A checkout field's key is its position, and that is load-bearing
The website writes each Order Extra Field answer under `custom_{index}` — the
field's index in the `fmp_order_custom_fields` option — and the admin order
screen, the kitchen monitor and every slip read it back by pairing that key
with the definition at the same index. Nothing stores the label alongside the
answer.

Two consequences:

- **The app does not derive the key**, it is published. Deriving it would mean
  a second implementation of a convention that is only a convention.
- **Reordering the fields in settings re-keys every past answer.** An old
  order then shows its answers against the wrong questions. That is the
  website's behaviour and no route can fix it; it is written down so nobody
  blames the app for it.

A definition that cannot be drawn — no label, unknown type, or a select with
no options — is **dropped after its index is taken**, so removing one does not
shift the keys of the ones after it.

## A required checkout field is not required on the block checkout
The classic checkout validates them: `PickupDelivery::validate_custom_checkout_fields`
adds a `wc_add_notice` error and the order stops. The **block** checkout does
not — `checkout-pickup-delivery/index.js` renders the asterisk and never calls
`setValidationErrors`, and the Store API saves whatever arrives without
checking. So a store on the block checkout has required fields that are not.

That is a pre-existing gap and not one the app created, but it decided the
shape of task 8.2: the app validates in its own `Form` pass, and **no
validation was added server-side**, because the Store API is shared with the
website's block checkout and enforcing it there would start rejecting orders
that store accepts today. Raised in `PLAN.md` as an open dependency instead.

The honest limit: a crafted request can still place an order without a
required answer. The same is true of the website.

## An empty variation attribute means "any", and looks like broken data
`Build Your Pizza`'s three sizes were seeded with **empty** attribute values —
`{"pa_size": ""}` on every variation. WooCommerce reads an empty value as
**any**, so all three matched every size, at three different prices, and the
website would have served whichever came first.

Through the Store API that surfaced as `value: null` on every variation, which
made the dish unorderable by anything that matches a term to a variation. The
first read of it looked like a Store API limitation for custom attributes. It
was not; it was the demo data.

The attribute was also *named* `pa_size`, as if it were a taxonomy, when it is
a custom attribute — so "pa_size" is what a customer would have read on the
website too. Both fixed on the dev site: the attribute is `Size`, and the
variations carry `Small`, `Medium`, `Large`.

**The app still honours "any".** `VariationSelection` treats an empty value as
a wildcard rather than a literal, because a store may genuinely use one — a
"Large, any crust" variation is a real thing. Matching it literally would make
it match nothing.

## What the Store API gives for a variable dish, and what it does not
Settled by reading the live payload rather than the docs:

- `attributes[]` has `name`, `taxonomy`, `has_variations` and `terms[]`. For a
  **custom** attribute — what a restaurant types in rather than registering —
  `taxonomy` is null and **every id is 0**, on the attribute and on every
  term. So nothing can be matched on ids; `name` and `slug` are the only
  identifiers that work for both custom and taxonomy attributes.
- `variations[]` has `id` and the attribute values that name it, **and no
  prices**. There is no price per variation anywhere on the parent.
- `GET /products/{variation_id}` *does* work and returns the variation as a
  product of its own, with its price and its own stock state. A variation can
  be sold out while the dish is not, so this is worth reading rather than
  interpolating from the parent's range.
- `include=28,29,30` returns **nothing**: the products collection excludes
  variations. They can only be fetched one at a time.

So the app reads the chosen variation on demand, cached per id by
`productProvider`, and flipping back to a size already seen costs no request.

### The add-to-cart contract
`{ id: <parent>, quantity, variation: [{ attribute, value }] }`. The **parent's**
id, not the variation's — the server resolves it and answers with a line under
the variation's own id, which `FINDINGS.md` already records elsewhere.

`attribute` is sent **verbatim from the payload**. The Store API sanitises it
to the variation's meta key itself, so `Size` and `size` both resolve to
`attribute_size`; sending what the payload gave us keeps one fewer rule in the
app.

### `item_data` is empty for a variable line
The chosen size is in the cart item's **`variation`** key and nowhere else, so
a line summary built only from `item_data` shows two sizes of one dish as two
identical rows. Order lines are fine without any of this:
`get_formatted_meta_data()` already formats the variation attributes, so
`/app/orders/{id}` carries "Size: Small" as ordinary line meta.

## The selection was always there — just never kept
The reorder problem looked like it needed new data. It did not. By the time
`AppCartAddons::add_to_cart_data` runs, the app has already sent exactly what a
reorder needs: `{group_id, option_ids, quantities}` or `{group_id, text}`, the
payload `cart/add-item` accepts. That array was used to build the website's own
cart rows — names, values and prices, through `AddonFields` — and then thrown
away, and only the rows reached the order line.

So task 7.4 is three lines of real work: keep the submitted array on the cart
item beside the display rows, copy it to the order line at checkout, hand it
back. Nothing is reshaped anywhere, which is the point — **the stored payload
and the request body are the same thing**, so the round trip cannot drift. The
alternative, reconstructing a selection from `[Make it a meal] = No thanks`,
had no way to be right.

Verified by re-submitting the route's own answer, unmodified, to
`cart/add-item`: a radio, two checkboxes and a textarea came back as
`Medium 12"`, `Mushrooms`, `Basil` and "Extra napkins please".

### Presence is the signal, not content
`_fmp_addon_selection` is written **even when empty**, so its presence means
"this line's choices were recorded" and its absence means the order predates
the feature. Content alone could not tell the two apart: a line with no
add-ons and a line whose add-ons were lost both have nothing to show.

That absence is not an automatic refusal. If the dish takes **no choices
today**, an old order is still reorderable — there was nothing to lose. Only
an old line whose dish has add-on groups comes back
`choices_not_recorded`. On the dev site every dish matches a global add-on
group, so in practice every pre-7.4 order refuses; on a store without global
add-ons most will not.

### App-only fell out of the design rather than being bolted on
`keep_selection` guards on the **cart item key**, not on the request: only
`woocommerce_store_api_add_to_cart_data` writes `fmp_addon_selection`, so a
website order has nothing to copy and the hook returns immediately. No request
sniffing, no `is_rest` check, nothing to get wrong later. The meta is
underscore-prefixed and added to `woocommerce_hidden_order_itemmeta`, so it
reaches no order page, email or slip.

## Every line of the vendor list, against the plan
The section below settles whether `FEATURES-FROM-DEVELOPER.md` is *accurate*.
This one settles whether the plan **covers** it: all 39 sections walked against
`PLAN.md` and `PROGRESS.md` on 2026-11-12, so "checked line by line" is
auditable rather than asserted.

**Nothing new is missing from the ordering path.** Phase 8 found those, and a
second walk found no more. The three gaps this one did turn up are all
presentation, which is the result worth keeping — see the end.

Verdicts used below:

- **Done** — shipped; the owning task is in brackets
- **Scheduled** — a `todo` task owns it
- **Server-side** — works for an app order with no app code; the app neither
  helps nor hinders
- **v1 exclusion** / **v2** — deliberate, per `PLAN.md`
- **Website-only** — can have no app counterpart: shortcodes, layouts, page
  builders, wp-admin
- **App-owned** — the app decides this for itself and does not read the
  store's setting
- **Gap** — real, and no task owns it

### Free — 15 sections
| § | Section | Verdict |
|---|---|---|
| 1 | Two Data Sources, One Menu | **Done, with one gate missing.** WooCommerce mode is the app's whole premise [2.1–2.3] and categories are WooCommerce's `product_cat` [2.1]. A site in `food_menu_post` mode has no Store API and no `fmp/v1/app` routes, and the app does not yet say so — 8.7, scheduled. Menu slug and the admin screens are website-only |
| 2 | Layout Library That Sells Food | **Website-only.** Layout families, isotope, masonry, responsive columns and numbered paging are shortcode rendering. The app's counterparts are its own: category filter and paging [2.2], design system [1.3] |
| 3 | Shortcode Generator | **Website-only.** An app has no shortcodes — the same reason §5.4 is not a gap |
| 4 | Works With Your Page Builder | **Website-only.** Gutenberg, Elementor, WPBakery |
| 5 | Detail Page Control | **Scheduled.** The eight `hide_*` toggles are 10.1. The two colour controls are **app-owned** [1.3]. "Per-item overrides" are per *shortcode*, not per dish |
| 6 | Food Location & Multi-Branch | **Done.** Branch list [5.3], menu scoped by `X-FMP-Branch` [5.5], branch on the order [6.2], cart revalidated at the switch [6.6]. The floating location button is website UI; the app has its own selector [5.5]. `fmp_checkout_show_location` is 10.2 |
| 7 | Online Ordering with WooCommerce | **Done.** AJAX add-to-cart [4.5, 4.6], stock and availability [2.3, 8.1, 8.3]. "Blocks support" is **load-bearing rather than irrelevant**: the Store API *is* the Blocks API, so every app read and write rides the route the block cart uses — including its looser required-field behaviour [8.2]. Gateways: cash on delivery [6.3], the rest Phase 12 |
| 8 | Floating Mini Cart | **Done / app-owned.** The app has its own mini cart [4.6], with add-on and fee lines [4.3] and its own empty state [4.5]. Drawer side, opening behaviour, overlay, CSS-class binding, page exclusions and theming are website settings with no app meaning. The coupon form is **v2** |
| 9 | Table Reservation (now Free) | **v1 exclusion** — and the one worth re-making deliberately, per the section below |
| 10 | Tips & Gratuity (now Free) | **Scheduled** — 9.4 |
| 11 | Automatic Discounts (now Free) | **Partly done.** The cart already charges the discounted price [4.3]. Saying so on the menu is 9.1, the badge 9.2, recording it on the order 9.3 |
| 12 | Special Menu Popup (now Free) | **Scheduled** — 9.5, which also gives the banner carousel a real tap target |
| 13 | Currency, Pricing & Formatting | **Done.** `Money` holds minor units and formats from the Store API's own currency block — separators, decimal places, prefix and suffix [1.4]. The plugin's own currency settings are dead in the mode the app needs: `Fns::getCurrency()` only labels admin fields and prices the post type, and `trailing_zeroes` is guarded by `! has_pro()` while the app requires Pro. WooCommerce mode formats through `wc_price`, which is what the Store API reports |
| 14 | Branding & Experience | **App-owned.** `primary_color` and `company_logo` are never read; the app's theme is 1.3. The preloader and the React settings panel are website and wp-admin. See the end |
| 15 | Built for Real Sites | **Server-side, bar one.** HPOS is safe: the `fmp/v1/app` routes use WC CRUD, and their only `get_post_meta` calls are on **products**, which are still posts. Performance, upgrades and docs are the server's. **Translation is a gap** — see the end |

### Pro — 24 sections
| § | Section | Verdict |
|---|---|---|
| 1 | Premium Layout Library | **Website-only.** 20+ layouts, detail popups, AJAX pagination and Elementor widgets are all shortcode rendering |
| 2 | Rich Menu Item Data | **Done, bar one.** Variable pricing [8.1], regular and sale price [2.3], ingredients and nutrition [2.7], food tags [2.4]. Reviews are star and count only; the list and leaving one is 10.3 |
| 3 | Product Add-ons | **Done, all seven.** Groups and field types [4.1], server-side validation [4.2], price impact [4.3], and the quick-add gate via `requires_choices` [4.7]. §3.7 "carried through" holds for an **app** order too: `AppCartAddons` writes the website's own `fmp_addons` cart shape, so `FrontendCartAction::display_checkout_order_line_item` fires on a Store API order and the selection reaches the admin order, the emails and every slip. The separate `_fmp_addon_selection` [7.4] is the one that stays hidden, on purpose |
| 4 | QR Code Table Ordering | **v1 exclusion** — moot without dine-in |
| 5 | Pickup, Delivery & Dine In | **Done, minus dine-in.** Pickup and delivery with their own schedules [5.1, 5.4], date and time [8.4], closed days and holidays [5.2], pre-order window [8.4], per-branch overrides [5.3], order type on every surface [6.2]. Dine-in and its table list are the exclusion — and a store running **only** dine-in still has no order type in the app, which is an open dependency rather than a task. §5.6's "5 minutes" does not hold |
| 6 | Time Slot Order Limits | **Done.** Pickup and delivery caps and the statuses that count [5.2], per-branch overrides [5.3]. Of the three enforcement gates the app uses the API one, and checkout refuses a full slot regardless [6.2]. Dine-in caps follow dine-in |
| 7 | Timed Products | **Done** — 8.3 publishes availability and the menu honours `fmp_timed_products_behavior`. `TimedProducts::unavailable_at()` answers both it and 5.2 |
| 8 | Custom Order Statuses | **Done, bar the icon.** Unlimited statuses land in Active unasked [7.1], the colour draws the pill [7.2], and the drag-sorted pipeline builds the tracking stages [7.3]. Per-status email, SMS and WhatsApp are **server-side**. The per-status **icon** is a gap — see the end |
| 9 | Order Timeline & Customer Tracking | **Done, by a different route.** `/app/orders/{id}/tracking` rather than the public page [7.3]. §9.3 and §9.4 are two of the four claims that do not hold. The tracking page's own title and notes are website surface; new-order flagging is wp-admin |
| 10 | Order Bumps | **v2** — upsells, the cart's cross-sell carousel |
| 11 | Custom Checkout | **App-owned / scheduled.** The app's checkout is native and single-screen by design [6.1]; layout options, the custom heading and the Place Order text are website settings it does not read. Section-level visibility is 10.2 |
| 12 | Checkout Extra Fields | **Done** — 8.2, keyed by position because that is the website's own convention. Required is validated in the app's own `Form` only: the Store API accepts a missing one exactly as the block checkout does, raised as an open dependency instead of committed |
| 13 | Visual Table Reservation & Layout Designer | **v1 exclusion** — follows reservations |
| 14 | Advanced Discounts | **Scheduled.** 9.1–9.3 cover the fixed, scoped and threshold discounts the same way as the free percentage engine — the payload and the order meta are shared |
| 15 | POS Printing | **v1 exclusion** as a feature — no app prints — but **server-side** in effect: every slip is fed by app order data, and §3.7 above is why the kitchen slip has its add-ons |
| 16 | SMS & WhatsApp Notifications | **Server-side.** Fires for an app order as for a website one, custom statuses included. The app's own channel is push, 10.4 |
| 17 | Kitchen Monitor | **v1 exclusion** — staff |
| 18 | Front-End Staff Dashboard | **v1 exclusion** — staff |
| 19 | Order Management (Front-End) | **v1 exclusion** — staff |
| 20 | Inventory Management | **v1 exclusion** as a screen, **server-side** in effect: deduction on sale, restore on cancel or refund, and overselling protection all apply to an app order |
| 21 | Inventory Reports & Analytics | **v1 exclusion** — staff |
| 22 | Role Manager | **v1 exclusion** — staff. The app authenticates customers only [3.1] |
| 23 | Developer & Integration | **Why Phase 3 exists.** §23.1's `fmp/v1` is nonce-gated and unusable from a mobile client, which is the whole reason for the `fmp/v1/app` namespace |
| 24 | License, Updates & Support | **Website-only** — wp-admin |

### The walk found three gaps, and all three are presentation
Recorded as open dependencies in `PLAN.md` rather than as tasks, because each
is a decision before it is work.

- **The app reads none of the store's presentation settings.** `primary_color`,
  `company_logo`, the detail page's two colour controls, the custom checkout
  heading and the Place Order button text are all configurable on the website
  and all ignored. The scheduled exceptions prove the rule: 10.1 and 10.2 are
  in the plan because their toggles **hide information**, not because they
  restyle it. So the line is that the app honours the store's *rules* and
  *data* and owns its own *appearance*. Worth writing down because nobody
  decided it — it fell out of designing every screen from `All Screens.dc.html`.
- **The app has no localization layer at all.** No `lib/l10n`, no
  `flutter_localizations`, no `intl`, no `AppLocalizations` — every string the
  app owns is hard-coded English. What the *server* sends arrives in the site's
  language: status labels, checkout field labels, add-on names, error messages.
  So a translated store already gets a **half-translated app**, which is worse
  than an obviously English one. Free §15.1 ships POT files and WPML and Loco
  support; no task owns the app half.
- **A custom status has an icon, and the app draws only its colour.**
  `AppOrdersApi::status_color()` and `AppTrackingApi` publish `status_color`
  and nothing publishes the icon, while Pro §8.2 sells both. The smallest of
  the three: one payload field and one widget.

None of the three blocks an order, which is why Phase 8's audit did not catch
them — it looked for orders **the website can take and the app cannot**. These
are orders the app takes and then draws in its own clothes.

## What the vendor's own feature list does and does not settle
`FEATURES-FROM-DEVELOPER.md`, from the plugin developer, lives **outside this
repo** in the sibling folder `../food menu files/`. It is the master inventory
behind the Food Menu landing page — 24 Pro sections, 15 free ones, written
from the settings panel and controllers.

Checked line by line against both plugin codebases on 2026-11-11. It is
substantially accurate and is the best statement of *intent* available, but it
is marketing copy and **not a specification**. Four claims do not hold:

| Claim | What the code does |
|---|---|
| 9.3 "customers check progress with order ID and email" | The tracking page is keyed solely on `fmp_tracking_token` from the URL. There is no lookup form anywhere |
| 9.4 "configurable link format" | `fmp_tracking_link_format` is an `htmlFor` on a read-only `<code>` block showing `/fmp-track/{token}`. Nothing writes or reads it as an option. The **expiry** is configurable |
| 5.6 "Minimum lead time — no orders for 5 minutes from now" | The lead time is `delivery_preparation_day`, in **whole days**. `pickup_prep_minutes` exists but is consumed only by `AppApiFns::asap_label()`, which this project added; it gates nothing on the website |
| 5.4 detail page "per-item overrides" | Per **shortcode**, not per dish — `$scDetailsMetaFields` / `fmp_sc_details_settings`. There is no app equivalent, and none is wanted: an app has no shortcodes |

So: treat it as a map of what the product claims to be, and the code as what it
is. Where the two disagree the code wins, and the disagreement is worth sending
back — these four were.

## Reservations, tips, discounts and the special menu are now free features
The vendor list marks all four "(now Free)", and the code agrees: the
controllers live in `tlp-food-menu`, and the `has_pro()` calls inside them gate
**extras** only — the reservation form's country list, the special menu's
presets and page exclusions, and a guard in `Discount` that steps aside so Pro
can price the cart item without double-discounting. Switch Pro off and all four
still work.

This does not change v1's scope, but it changes the weight of one exclusion.
**Reservations are no longer a Pro extra**; they lead the free half of the
product, so every site that can run this app also has a booking engine the app
has no screen for. Recorded so the decision is re-made deliberately rather than
inherited.

## Two parity worries that turned out to be already handled
Checked while reviewing the vendor list, and both were already right. Recorded
so nobody investigates them twice:

- **Closed days and holidays.** `AppSchedules::closed_days()` calls the same
  `FnsPro::get_offday_schedule()` the website's own checkout uses, so a day the
  store is shut has no slots in the app either. Task 5.2 covered it.
- **Per-branch overrides.** `AppSchedules::interval()` and `slot_cap()` both
  take the location, so a branch running its own hours, intervals and slot caps
  is honoured. Task 5.3 covered it.

The pattern worth keeping: a feature named in the vendor list is not a gap
until the `fmp/v1/app` namespace has been grepped for it. Two of the five
things that looked missing were not.

## The tracking route answers a history, and the design wanted a plan
`GET fmp/v1/track/{token}` returns the timeline entries an order has passed
through and nothing else. **Every one carries `completed: true`** — the
website's own tracking page (`Timeline.js`) draws them as a list, marks the
last one current unless it matches `fmp_tracking_completed_status`, and stops
there. There is no four-step model, no percentage and no notion of a stage
still to come anywhere in either plugin.

The design assumes the opposite: four fixed steps, `pct` of `[12,45,78,100]`,
and different labels for pickup and delivery. Task 7.2 had recorded the gap as
"a step index only the tracking route knows", which turned out to be wrong in
both halves — the tracking route does not know it, and the estimate card never
needed it.

Three consequences, agreed before building:

- **The estimate card needed no tracking at all.** It is the order's own `eta`
  and type, both already on `/app/orders/{id}`. It was withheld for a reason
  that did not hold.
- **The progress strip needed a stage model that did not exist.** Inferring
  one from a status slug is exactly what 7.1 and 7.2 both refused.
- **So the plugin publishes it**, for the app only. The website's route keeps
  its payload and its expiry, and its page keeps drawing the history.

## A store declares its order of statuses by dragging them
The only sequence either plugin has. The Order Statuses screen sorts with
`@dnd-kit/sortable`, `save_statuses` replaces the whole array in that order,
and the shipped presets are pipelines — *Order Received, Prepping, In Oven,
Ready*. The admin copy calls them "workflow steps".

It covers the **middle only**. WooCommerce's own statuses are in
`PROTECTED_SLUGS` and cannot be redefined, so `pending`, `processing` and
`completed` sit outside the declared list and no end-to-end pipeline exists to
count against. `AppTrackingApi` therefore builds an order's stages as:

1. **What happened** — the timeline in time order, every entry reached.
2. **What is still to come** — the enabled custom statuses, in the declared
   order, not recorded *and* falling after the last one that was. A step
   earlier in the pipeline that never happened was skipped, not pending.
3. **The end** — `fmp_tracking_completed_status`, unless already present.

A store with no custom statuses gets **two** stages, not the design's four:
where the order is, and completed. That is the honest answer for a store that
never described a pipeline, and the strip reads it the same way.

### A finished order has no future, and completed is the easy one to miss
The early return was written for cancelled and refunded, which is the obvious
case — nothing is still to come for an order nobody is cooking. **Completed
needed it just as much**: without it the declared pipeline was appended after
completion and a delivered order read "2 of 6", with three steps apparently
still ahead of it. Caught only once the history row started drawing a strip
from the same numbers.

`is_failed` separates the two endings as finished-minus-completed, rather than
by listing cancelled, refunded and failed — so a store that renames
*completed* to "Picked up" still has exactly one success and the rest
failures.

## The order fixtures had gone stale by two fields
`order_delivery.json` and `order_pickup.json` were captured before task 7.2
added `status_color` and `is_active` to the single-order payload, so every
test using them was asserting against a payload the server no longer sends —
and `is_active` defaulting to false silently withheld the new estimate card
from both.

Re-capturing was not an option: the only pickup order on the dev site has
since been cancelled, and there is no processing one to capture. Diffed
against the live route instead, which showed the two missing keys and nothing
else of shape, and both were added with the values the live route returns.

The lesson is about captures generally: a fixture stops being a capture the
moment the payload grows, and nothing fails to say so — the parser fills the
gap with a default and the tests keep passing.

## A cash-on-delivery order's first stage reads "Pending payment"
WooCommerce writes `pending` and then `processing` in the same second, and the
timeline records both, so the strip opens on a status about money for an order
that was never going to be paid online. The website's own page shows it too,
and it is the store's own label, so it is drawn as recorded rather than
filtered — the app is not the place to decide a store's statuses are noise.
Worth knowing before anyone reads it as a bug.

## An order does not record its add-ons in a re-submittable form
An order line keeps its chosen add-ons as **display text** —
`[Make it a meal] = No thanks` — with no group id and no option id. So
nothing can rebuild a selection from an order: matching labels back to the
store's current groups breaks the moment an option is renamed, and picks the
wrong one silently rather than failing.

WooCommerce's own `order_again` does not help. It rebuilds a cart through
`woocommerce_order_again_cart_item_data`, and **neither plugin hooks it**, so
it drops every choice too.

A faithful "Reorder" therefore needs the plugin to store a re-submittable
selection on the line at checkout — and even then only for orders placed
afterwards. Task 7.4; kept out of 7.2 rather than shipped lossy.

## A pending page keeps a spinner, and `pumpAndSettle` never settles
Any list that reports another page to come holds a footer
`CircularProgressIndicator`, which animates forever — so a widget test of
paging times out before it can assert anything.

The first attempt worked around it with a page size of two, which quietly
created a state the app cannot reach: `hasMore` means a full page is loaded,
and ten order cards always overflow a phone, so the scroll listener always
has something to fire on. Testing an impossible state is worse than not
testing it.

Paging is tested through a `ProviderContainer` instead, and the widget tests
keep to a single page. The same applies to the menu list, which has the same
shape.

## `ltrim( $s, 'wc-' )` strips characters, not a prefix
PHP's `ltrim` takes a **character list**, so `ltrim( 'completed', 'wc-' )` is
`'ompleted'` — it ate the leading `c`. Task 7.1's status filter normalised
slugs that way and would have matched nothing for exactly the statuses it
cared about. `str_starts_with` instead.

Caught before it ran, and grepped across both plugins: no other instance.
Worth knowing because `wc-` prefixing is everywhere in WooCommerce code and
the failure is silent — a list that simply never matches.

## Define a status group by its endings, not its members
The app's order history splits Active from Past. The obvious implementation
lists the active statuses, and it is wrong here: this plugin lets a store
create its own, so a custom "Out for delivery" would fall out of **both**
tabs and vanish from the screen.

Naming the **finished** statuses instead — completed, cancelled, refunded,
failed — makes anything unrecognised active by default, which is the safe
direction: a store sees an order it is still working on rather than losing it.
`fmp_app_finished_order_statuses` covers the store whose custom status is an
ending.

The same rule, same default, already existed in
`OrderTracking::should_flag_as_new()` for the staff badge.

## The website's branch-vs-cart pass can never run for the app
`FoodLocation::validateCartLocation()` in the free plugin removes cart lines
the chosen location does not serve, and it is hooked on
`woocommerce_cart_loaded_from_session` — but **only when the
`fmp_location_id` cookie is set**. The app sends its branch as the
`X-FMP-Branch` header and has no cookie at all, so that pass never registers
for a mobile client.

The hole was not theoretical: the app could fill a cart at one branch, switch
to another, and have the order stamped with — and routed to — a branch that
cannot make it. Nothing in either plugin refused it. `AppBranchScope` scoped
product *queries* and stamped order meta; `AppCartAddons` validates add-ons
and never looks at the location; `SlotsApi` evaluates the cart against a
branch but only for *time*, and only as advice on a GET.

## One Store API hook both warns and refuses
`woocommerce_store_api_cart_errors` is called from `CartController::validate_cart()`,
which has two callers that behave differently:

- **checkout** lets the `InvalidCartException` out, so the order is refused
  with a **409** whose top-level `code` is the first `WP_Error` code added —
  `fmp_cart_item_branch`, not WooCommerce's own `woocommerce_cart_error` — and
  whose `data.cart` carries the refreshed cart, exactly like a total mismatch;
- **`get_cart_errors()`** catches it and merges it into the cart response's
  `errors` array instead, which the cart screen already renders.

So one hook gives both the warning on the cart screen and the hard refusal at
checkout, with no second implementation to keep in step. The app needed no
new classification either: `CheckoutFailure` matches on the substring
`cart_item`, so `fmp_cart_item_branch` already lands on
`CheckoutFailureKind.cart` with no retry offered. A test pins that, because it
is true by coincidence of naming rather than by design.

## Sampling an `AsyncValue` answers for a cart that has not loaded
`BranchSwitcher.check` first read `ref.read(cartControllerProvider).value` and
treated null as "nothing in the cart to lose". That is right only once
something else has loaded the cart — and the likeliest moment for the branch
picker to be opened is a **cold start**, where nothing has. The dialog would
not appear, and the dish would go without being mentioned: precisely the
failure task 6.6 exists to prevent.

`await ref.read(provider.future)` instead. A widget test caught it, because a
test harness has no cart bar quietly loading the cart in the background the
way the real shell does — which is the same reason the bug would have survived
manual testing.

## `has_options` knows about variations and nothing about add-ons
WooCommerce's `has_options` is `WC_Product::has_options()`, which is true for a
variable product and false for a simple one. Food Menu's add-on groups are the
plugin's own feature and never enter into it, so a **simple** dish carrying a
*required* add-on group arrives over the Store API as
`has_options: false, type: "simple"` — indistinguishable from a dish that
needs nothing. The seeded "Fresh Lemonade" is exactly that dish, and the
quick-add `+` offered a one-tap add the server then refused with
`fmp_app_addon_required`.

`Product.canAddDirectly` had carried a comment claiming `has_options` covered
both since task 2.3. Nothing had exercised it, because until task 4.7 the `+`
did not add anything.

The plugin now publishes `requires_choices` (food-menu-pro#22) on its Store API product
extension, and the app reads `needsChoices = hasOptions || requiresChoices`.
`has_options` is left alone: filtering `woocommerce_product_has_options` would
have fixed the app for free, and changed how every shop loop on the **website**
renders its add-to-cart button along the way.

## Two Store API extensions with the same namespace: the second wins, silently
`ExtendSchema::register_endpoint_data()` stores callbacks at
`$extend_data[ $endpoint ][ $namespace ]`. A plain assignment — no check, no
warning. So registering `food-menu-pro` against the product schema a second
time to add `requires_choices` would have *replaced* the registration that
publishes `ingredients` and `nutrition`, and the only symptom would have been
two fields quietly gone from the product response.

One class per endpoint and namespace, therefore. Pro's is
`Api/App/AppProductStoreApi.php` (was `ProductFoodDataStoreApi`, renamed
because it is no longer only about food data), and anything new about a
product goes into its payload rather than into a class of its own.

## A required add-on group is not only one marked required
`AppCartAddons` refuses a group with nothing chosen when it is `required`
**or** when `min_selection > 0` — the admin screen lets a group ask for two
of something without ticking required. A free-text group is the exception: it
goes by `required` alone, since there is no minimum to apply.

The rule now lives once, in `AppAddonGroups::requires_choice()`, called both
by the validator that enforces it and by the Store API field that advertises
it. Had they been written twice they would have drifted, and the symptom
would be the worst kind: a `+` that offers an add the server then refuses.

## Inserting a widget at the top of a list throws away the state below it
The checkout's refusal banner goes in at the front of the `ListView`'s
children. Children are matched to elements **by position**, so every section
after the insertion point shifted by one, failed to match, and was rebuilt
from scratch — new `State`, new `TextEditingController`s, and the customer's
name, phone and notes gone.

That is precisely the failure task 6.5 exists to prevent, and the test for
"keeps every field the customer filled in" is what caught it. The fix is a
key on `ContactDetailsSection`, which makes the match by identity rather than
position. Anything stateful below a conditionally-inserted sibling needs one.

## `expected_total` only refuses a total that went *up*
WooCommerce's checkout takes `expected_total` in **minor units** and compares
with `(int) $actual_total <= (int) $expected_total` — so sending a number
larger than the real total passes, which made an early probe look as though
the parameter was ignored.

What it does guard is the case that matters: a price or fee that rose between
the screen being drawn and the button being pressed is refused with a 409
`woocommerce_rest_checkout_total_mismatch` rather than silently charged. And
the refusal **carries the refreshed cart** under `data.cart`, so the summary
can catch up without another request.

## WooCommerce entity-escapes its own error messages
The total-mismatch sentence arrives as "The order total changed from
&#036;0.01 to &#036;3.95" — `esc_html` applied to a `wc_price()` string. Any
server message shown to a customer therefore has to go through `plainText()`,
the same as every other field from WordPress. It is easy to miss because most
error messages contain no markup at all.

## The Store API can read an order back, but not enough of one
`GET wc/store/v1/order/{id}?key=…` exists and answers with the items, the
totals and the addresses — for the signed-in customer, with the app's bearer
token, which is the part that was in doubt.

It is still not enough. It carries **no order number**, no date, no payment
title, and none of the plugin's own fields: not the order type, not the
pickup or delivery time the customer chose, and not `_fmp_tracking_token`,
without which the design's "Track order" button has nothing to open. Its
`extensions` block comes back empty.

The checkout's own response is no better — that one echoes the plugin's
extension *schema* with its defaults rather than the saved order. So neither
can be used, and `GET fmp/v1/app/orders/{id}` (food-menu-pro#21) is what the
order-received screen reads.

## `CrossAxisAlignment.stretch` in a scroll view asks for infinite height
The order-received screen's three tiles are a `Row` with `stretch`, so they
share a height. Inside a `SingleChildScrollView` that throws:
"BoxConstraints forces an infinite height" — stretch means "as tall as the
Row", and the Row's height is unbounded in a scroller.

`IntrinsicHeight` around the Row is the fix. Worth knowing because the
failure arrives as a `pumpAndSettle` timeout in whatever test touches the
screen, several layers from the cause.

## WooCommerce already refuses a gateway the store has switched off
Task 6.3 was written as "server-side validation that it is an enabled
gateway", and that validation turned out to exist: `POST checkout` with
`payment_method: cheque` on a store where cheque is disabled answers
`woocommerce_rest_checkout_payment_method_disabled` — "Check payments is not
available for this order—please choose a different payment method".

So Pro adds no validation of its own, deliberately. What it adds is the
**list**: the Store API's cart reports gateway ids and nothing else, and the
words beside a radio button are the merchant's, translated and often renamed.
`GET fmp/v1/app/payment-methods` answers with the title and description, and
with `supported` — whether this app can carry that gateway through to a
placed order, which is the app's reach rather than the store's.

## Enabled is not available, and an empty list is not an unknown one
Two different questions, and the app needs both. `/app/payment-methods` lists
what the store has **enabled**, which does not depend on a cart and is stable
for the session. `Cart.payment_methods` lists what is **available for that
cart**, which WooCommerce recomputes per order and can narrow by country or
total. The checkout intersects them.

`PaymentMethods.offered` therefore takes a **nullable** list: null is "the
cart has not been read yet" and leaves the whole list standing, while an
empty list is a real answer — nothing can pay for this cart — and leaves
nothing to show. Collapsing the two blanked the section on first paint.

## The checkout extension is all-or-nothing
`POST wc/store/v1/checkout` rejects the whole request with
`rest_invalid_param` when the `food-menu-pro` extension block is missing *any*
of its nine keys — "extensions > food-menu-pro > fmp_pickup_date is not of
type string". The schema types them all as strings and an omitted key arrives
as null.

So a delivery order still sends the pickup keys, and an app with no dine-in
screen still sends `fmp_dinein_date`, `fmp_dinein_time` and
`fmp_dinein_table`, all empty, plus `fmp_custom_fields: {}`. `OrderDraft`
builds the full block every time for that reason, and a test counts the keys.

Going the other way, the **response's** extension block is the schema's
defaults — all empty — not what was saved. The order cannot be read back from
the checkout response; task 6.4 re-reads it.

## WooCommerce wants a billing address even for a pickup order
A pickup customer never gives an address in the design, which draws the branch
instead. WooCommerce does not care: `POST checkout` with a name, email and
phone and no street is refused with `woocommerce_rest_invalid_address` —
"Street address is required, Town / City is required" — whatever the order
type, and whether or not the cart needs shipping.

So an address is required to order at all, not only to have one delivered.
The checkout asks for one on both types, and says so differently: "Add a
delivery address first." against "Add an address to your account first.".

## The branch never reached an order placed from the app
The free plugin writes `fmp_location_name` from a posted checkout field or the
`fmp_location_id` cookie, and the app has neither — so every app order was
filed under no branch, and the per-slot counting, which matches orders on
exactly that meta, never counted one. A branch's cap could be used up by app
orders while the app was still being offered the slot.

Fixed in the plugin (food-menu-pro#19) rather than worked around in Dart:
`AppBranchScope` already reads `X-FMP-Branch` on every REST request, so it
stamps the order too, resolving the name from the term server-side. The app
sends nothing new — a name the client supplied could be stale or translated.

## A spinner behind a modal is a frame loop that never settles
`pumpAndSettle` timed out on the first "it places the order" test. The cause
was not the dialog: the button's `CircularProgressIndicator` was still
animating behind it, because the busy flag was cleared in a `finally` that ran
*after* the dialog was dismissed.

Clearing it before showing the dialog fixes both the test and the real screen,
where a spinner was quietly running under the confirmation.

## Seeding a text field from a provider is a setState during build
The checkout prefills its name and phone from the account, which arrives a
frame or two after the first build. Writing `controller.text` from inside
`build` looks harmless and is not: the controller notifies its `TextFormField`,
which calls `FormState._fieldDidChange`, which calls `setState` on the ancestor
`Form` — while that same `Form` is building. The framework throws.

`ref.listen` is the fix, not `ref.watch`: the listener fires after the frame.
The initial value still comes from a `ref.read` in `initState`, which is
before the first build rather than during it. The address form gets away with
`_seed` in `build` only because it seeds **before** its controllers exist, by
constructing them with the text already in place.

## A prefill flag per form locks out the field that arrives late
The same prefill originally had one `_seeded` flag for the whole card. The
name comes from the account and the phone can come from the chosen address,
which is a round trip behind it — so the name seeded first, set the flag, and
a customer whose number was only on their address never saw it filled in.

One flag per field. They are also set when the customer types, so a field
they deliberately cleared is not refilled when the address book lands.

## A reserved error line reads as a gap when nothing can be reported
`AuthField` sets `helperText: ' '` so the box does not jump when an error
appears. On the checkout's order notes — the one field with no validator —
that blank line sat at the bottom of the card looking like a mistake, and
between two fields that *can* error, the message landed hard against the next
label. Both were only visible on the handset. The reserve is now tied to
having a validator, and the checkout puts 8dp between its fields.

## An open day with no hours is not a closed day
The plugin stores a weekly schedule as `{ day: { is_open, slots: [{start,
end}] } }`, and a day can legitimately be **open with no slots at all** —
which the website reads as no time restriction, not as closed. The dev store
is in exactly that state out of the box.

So "closed" cannot be derived from an empty slot list. `get_offday_schedule()`
is the only thing entitled to decide it, and it has a second rule worth
knowing: a day whose slots are *all* malformed — a start with no end — counts
as closed, while a day with no slots at all does not.

## A silent fallback can send someone to a closed door
`GET /app/order-types?branch=<id>` first answered an unknown branch with the
store-wide schedule, because the helper it leans on returns null both for "no
such branch" and for "this branch has no schedule of its own" — and the second
of those *must* fall back.

Those two cases needed separating. A branch that no longer exists is now a
404; a real branch without its own hours still falls back, per type, so a
location with custom pickup hours and no delivery hours does not lose
delivery. The failure mode of getting this wrong is not an error message —
it is a customer shown the wrong opening hours standing outside a shut
branch.

## Restoring a cart has to beat the first request to the server
The `Cart-Token` identifies a guest cart, and the Store API issues a fresh one
to any request that arrives without it. So reading the stored token
*asynchronously while the app starts* is not enough: whichever request goes
out first decides which cart the session belongs to, and a restore that lands
a moment later is already too late — the saved cart is orphaned and the
customer sees an empty one.

`StoreSessionNotifier` is therefore an `AsyncNotifier` whose `build()` does the
restore, and `StoreSessionInterceptor.read` is async and awaits it. That
mirrors what `AuthInterceptor` already does with the keychain, for the same
reason.

Only the cart token is persisted. The nonce comes back on every response and
is short-lived, so storing it buys nothing and risks replaying a stale one.

## A Stack sized to a Text puts a floating bar where nothing can tap it
The floating cart bar is `Positioned(bottom: 0)` inside the shell's `Stack`,
whose other child is `navigationShell` and therefore fills. A widget test that
stood in a bare `Text` for that child got a Stack sized to the text, which put
the bar outside the viewport — and `tester.tap()` reported only a hit-test
*warning* before failing on the assertion afterwards.

The harness now uses `Positioned.fill`. Worth watching for generally: a tap
that silently misses reads exactly like a widget that ignored it.

## A test helper that takes an object can be handed a different one
Three of the store-session tests passed a freshly built fake into the
container helper and then asserted on the `setUp` instance. One failed
honestly; the other two **passed for the wrong reason**, asserting an empty
write log on a store nothing had ever written to.

The helper now builds the fake itself and keeps it, so a test can only assert
on the instance actually in use. Any fake reachable by two names is one
refactor away from this.

## Clearing the cart is the one Store API route that does not return a cart
`GET /cart`, `cart/add-item`, `cart/update-item` and `cart/remove-item` all
answer with the whole cart, which is why a mutation never needs a follow-up
read. `DELETE /cart/items` does not: it answers with the **items list**, which
after a clear is `[]`. Taking that as the new state would leave the totals
showing the old amount on an empty cart, so `CartRepository.clear()` reads the
cart back.

## A dish opened by deep link has nothing to pop
`context.pop()` throws `GoError: There is nothing to pop` when the dish is the
first route in the stack — which is what a deep link, a notification tap or a
cold start on a dish URL produces. The dish is normally pushed over the menu,
so this never showed up in the app itself; it surfaced in a widget test that
pumped the dish as the router's initial location.

`closeDish()` pops when it can and otherwise goes to the menu. It is used by
the close button, the error screen's "Back to the menu" and the add-to-cart
success path alike.

## A fake that fails "the next call" fails the wrong one
`FakeCartRepository.failNext` was spent on the controller's own first read
rather than on the mutation the test meant to fail: a controller reads the
cart the moment it is first touched, and in a widget test that happens inside
the tap being tested. The symptom is a test that sees no error anywhere and no
obvious reason why.

Hence `failNextWrite`, which only fires on a mutating call. Worth copying into
any fake whose subject loads lazily.

## The add-ons endpoint nests its currency; the Store API does not
`GET /fmp/v1/app/products/{id}/addons` returns `{ product_id, currency: {…},
groups }`, with the `currency_*` keys **inside** a `currency` object. Every
Store API price block repeats those same keys **inline** instead, and the
cart-item extension added in task 4.3 follows the Store API.

`Currency.fromJson` reads the keys off whatever map it is handed, so pointing
it at the wrong level does not fail — it falls back to USD with an empty
prefix and quietly renders `2.50` where the store wanted `$2.50`. Caught by a
fixture taken from the live dev store rather than written by hand, which is
the argument for capturing fixtures from real responses.

`ProductAddons.fromJson` now reads the nested block when there is one and the
root otherwise, so the same model can also read a cart item's
`extensions['food-menu-pro']`.

## A widget test taps nothing when the target is below the fold
The dish screen's add-on groups sit well past the bottom of the default
800×600 test surface. `tester.tap()` on an off-screen widget does not throw —
it derives an offset outside the viewport, hits nothing, and the test then
fails on the *assertion* instead, which reads exactly like the screen
ignoring the tap.

Anything inside the scrolling body is tapped through a helper that calls
`tester.ensureVisible()` first. Worth remembering for every screen whose
content grew past one viewport — see also the phone-width note below.

## An add-on group's id is its key, not its position
This one had no symptom. `addon_lists()` returns a dish's add-on groups, and a
group has two numbers attached to it:

- its **array key**, which is the id `GET /fmp/v1/app/products/{id}/addons`
  publishes and therefore the id the app sends back, and
- its **position** in that array, which is what the website counts with when
  it builds the `field_name` stamped on every cart entry.

They agree for a dish carrying its own add-ons, because that is a plain list.
They do not agree for **global** add-ons: `get_global_addon_data()` filters the
stored groups by their targeting and assigns into `$addons[ $key ]`, so a dish
matched by the second and fourth global group gets back keys 1 and 3 sitting at
positions 0 and 1.

Task 4.2 read the position. A selection sent with the id the app was given
landed on the wrong group, or on no group at all, and **nothing in the response
said so** — no error, no missing field, just a cart line without the add-on.
On the dev store `Cutlery` is global group 1, so every `group_id: "1"` the app
sent was silently discarded. Found in task 4.3, because the read path has to
publish truthful group ids; fixed there, with `AppAddonGroups` now the one
place that holds both identities.

The lesson that generalises: an id the plugin hands out and an index the plugin
counts with are not the same thing, even when they match on the data in front
of you. The seeded dev data had them matching for product-level add-ons, which
is why 4.2 looked right.

## A cart line is not always base price plus add-ons
The obvious way to give the app a price breakdown — send the add-on deltas and
let the app subtract — is wrong on this plugin. `price_calculate()` runs every
cart item through `Fns::discount_price()`, which takes a percentage off the
dish, and off the add-ons as well when `fmp_applicable_discount` is
`addon_total`. So `prices.price` can be less than base + the deltas, and by
different amounts depending on a setting the app cannot see.

Task 4.3 publishes two numbers instead of one:

- `addons_total` — the stored deltas added up. This is what the order line item
  records and what the website labels "Addons price".
- `addons_total_charged` — the add-on part of the price actually charged.

and derives `base_price` by asking `price_calculate()` what the line would cost
**with its add-ons removed**, then taking the add-on part as the remainder of
what the cart charged. That keeps
`base_price + addons_total_charged == prices.price` true by construction,
through any pricing rule, and parks rounding residue on the add-on side rather
than letting it break the sum. Distributing a percentage across the individual
add-ons and summing would have been the natural-looking alternative, and would
drift by a minor unit against the server's single-shot calculation — the same
class of bug as the 100-short total in task 4.2.

## Bundle ID is two-segment
`com.foodmenu` has no third segment, so `flutter create --org` could not
produce it (it always appends the project name). The IDs were set by hand in
`android/app/build.gradle.kts` and `ios/Runner.xcodeproj/project.pbxproj`.
Any future `flutter create` re-run over this project will reintroduce
`com.example` — re-check both files if that happens.

## Hook activation is per-clone
`core.hooksPath` lives in `.git/config`, which is not versioned. A fresh clone
has **no** attribution guard until `tool/setup_hooks.sh` is run. Worth a CI
check later if commits start arriving from other machines.

## The guard allows human co-authors
`.githooks/commit-msg` only blocks trailers naming AI tools
(claude/anthropic/copilot/gpt/openai/gemini/cursor/codex), bot addresses and
the 🤖 emoji. A normal `Co-authored-by: Name <email>` still passes, which is
intentional. Commented (`#`) lines are ignored.

## The plugin's `fmp/v1` API is a browser-only staff API
40 routes are registered under `fmp/v1`, and they cover back-office work:
inventory, purchase orders, suppliers, stock alerts, reports, order CRUD with
line items, dashboard stats. Exactly **one** is public: `GET /fmp/v1/track/{token}`
(customer order tracking).

The blocker is authentication. 34 handler sites across 10 API files begin with:

```php
$nonce = $request->get_header( 'x-wp-nonce' );
if ( ! wp_verify_nonce( $nonce, 'wp_rest' ) ) {
    return new \WP_Error( 'unauthorized', 'Authentication failed', [ 'status' => 401 ] );
}
```

A `wp_rest` nonce is derived from the logged-in **cookie session**, so no token
scheme can produce one. Verified against the running site: with a WordPress
Application Password, `GET /fmp/v1/dashboard/stats` returns 200 (it checks a
capability, not a nonce) while `GET /fmp/v1/orders` returns 401. These routes
are not reachable from a mobile client as written — they were built for the
plugin's own React dashboards, which run inside an authenticated browser.

Consequence: a staff-side app needs an auth path added on the plugin's
`mobile-app` branch — swap the nonce gate for a capability check that also
accepts Application Passwords (or a token), keeping the nonce as one accepted
credential so the existing React dashboards keep working.

> **Customer side resolved** by food-menu-pro#6 (task 3.1), which takes the
> other route: rather than relax the gate on 34 handler sites, it adds a
> `fmp/v1/app/*` prefix that never had one. The staff routes are untouched and
> still unreachable from a mobile client — which is fine, because the app is
> customer-facing. See *Bearer tokens, not a relaxed nonce gate* below.

## Customer-side ordering has a real headless path, via WooCommerce
The plugin exposes no customer menu/cart/checkout REST API — that flow is PHP
templates plus `admin-ajax` calls. But WooCommerce's own Store API
(`wc/store/v1`) is present and designed for headless clients:

- `GET /wc/store/v1/products` is public, no auth, and returns prices, sale
  flags and currency.
- Cart writes need two headers the API itself hands back: `Nonce` (a Store API
  nonce, returned on every response) and `Cart-Token` (a JWT identifying the
  guest cart). Verified: `POST /wc/store/v1/cart/add-item` with both headers
  added 2 × Iced Latte and returned a correct total.

So menu browsing and a guest cart work today with no plugin changes. What is
**not** covered is everything Food Menu layers on top of the cart — add-on
groups, pickup/delivery/dine-in order types with their time slots and per-branch
rules, tips, automatic discounts, branch selection. Those are cart/checkout
hooks and form fields, so they need Store API extension
(`woocommerce_store_api_register_endpoint_data`) or dedicated endpoints.

## The Pro CLAUDE.md REST table is partly stale
It documents `/qr-codes`, `/order-statuses`, `/timed-products`, `/reports`,
`/inventory-logs` and `/order-timeline` as top-level routes. On a live install
the actual paths differ — `/orders/statuses`, `/orders/{id}/timeline`,
`/reports/valuation`, `/reports/waste-cost` etc. Enumerate
`?rest_route=/fmp/v1` on the running site rather than trusting the table.

> **Corrected 2026-11-11.** This originally said `/qr-codes` and
> `/timed-products` "are not registered at all". They are — **when the feature
> is switched on**. Both register conditionally, and QR table ordering and
> timed products were off on the dev site when this was first written. A later
> enumeration with them on returned 71 routes including both. The lesson is the
> one the entry already gives, pointed at itself: enumerate the running site,
> and say *when* you enumerated it, because a conditional route is absent and
> present on the same install.

## Ingredients and nutrition in online-ordering mode — RESOLVED
> **Resolved** by food-menu-pro#5, which adds both to WooCommerce products and
> exposes them through the Store API. The analysis below is kept because it
> explains why the fix is shaped the way it is. The one line to carry forward:
> **do not merge the product Food Data box into `Admin\Metabox\PostMeta`** —
> its save is guarded by a post-type check, and relaxing that would run the
> whole `singleFoodMetaFields()` loop on every product save.

### Original analysis — ingredients and nutrition did not exist for products
The plugin's "rich menu item data — ingredients, nutrition facts, food tags"
applies to its **own `food-menu` post type**, not to WooCommerce products. The
app runs against products, because that is what online ordering requires, so
two of those three fields are unreachable.

Traced on a live install:

- `food-menu-ingredient`, `food-menu-nutrition`, `food-menu-tag` and
  `food-menu-unit` are registered for **`food-menu` only**. `get_object_taxonomies('product')`
  returns none of them.
- The **Food Data** metabox that captures them is registered against
  `TLPFoodMenu()->post_type`, i.e. `food-menu`
  (`food-menu-pro/app/Controllers/Admin/Metabox/PostMeta.php`). The only
  `add_meta_box( …, 'product', … )` in either plugin is for Reviews.
- The data itself is post meta — `_ingredient` and `_nutrition`, each an array
  of `{id, unit_id, value}` referencing ingredient and unit terms
  (`FnsPro::get_fm_ingredient_list()`).
- The tabs that display them render through the plugin's own
  `fmp_single_details` action, not WooCommerce's `woocommerce_product_tabs`.
- On the dev site: 18 products, **0** carrying `_ingredient` meta, and there is
  no admin UI that could add it.

**Food tags are fine**, via a different route: WooCommerce's own `product_tag`
taxonomy, which the Store API returns as `tags` on each product. That is what
task 2.4 shipped. It is *not* the plugin's `food-menu-tag` taxonomy.

To get ingredients and nutrition into the app, one of:
1. extend the Food Data metabox and its meta to `product` on the `mobile-app`
   branch, then expose both through REST — the faithful option, and it also
   fixes the plugin's own web UI in online-ordering mode;
2. model them as WooCommerce product attributes, which the Store API already
   returns — no plugin code, but a different data model from the plugin's and
   a manual migration for anyone already using `food-menu` posts;
3. leave both out of v1.

Option 1 was chosen and shipped. The taxonomies now take an optional
`object_types` key that is **merged with** `food-menu` rather than replacing
it, a separate self-contained metabox writes the same `_ingredient` /
`_nutrition` rows on products, and a Store API extension returns them under
the `food-menu-pro` namespace. Storage is byte-identical to the post type's,
so `FnsPro::get_fm_ingredient_list()` was untouched.

## Bearer tokens, not a relaxed nonce gate
Task 3.1 added `fmp/v1/app/auth/{register,login,refresh,logout}` plus the layer
the rest of the app API sits on. The decisions behind it, because several were
close calls:

- **A new prefix, not a relaxed gate.** Editing the nonce check on 34 existing
  handler sites would have put every staff route one mistake away from being
  public. The app's routes are new files that never had a nonce.
- **`determine_current_user`, not a custom permission callback per route.**
  Resolving the token into the actual WordPress current user means capability
  checks, WooCommerce customer sessions and `get_current_user_id()` all work
  untouched, which is what lets Phase 4's cart and Phase 6's checkout run
  against WooCommerce's own Store API rather than re-implementing them. The
  filter must be attached before anything first asks who is logged in, so it is
  booted from `FMP::init_hooks()` rather than the plugin's `controllers()` list,
  which runs on `init` and is skipped in debug mode.
- **No JWT.** `vendor/` is committed in both plugins, so a dependency would
  mean committing a library to ship four routes. Opaque tokens
  (`fmpa_{user_id}_{session_id}_{secret}`) carry the ids in plain text so a
  token resolves in one `get_user_meta()` read instead of a meta query, and only
  HMAC-SHA256 hashes of the secrets are stored — a leaked database row is not
  replayable. HMAC rather than `wp_hash_password()` because the secret is 256
  random bits, so there is nothing to brute force, and bcrypt on every
  authenticated request would be a self-inflicted denial of service.
- **Refresh reuse revokes the session.** Standard OAuth 2.0 BCP, and it has a
  direct consequence for task 3.4: **the Flutter client must serialise
  refreshes behind a single mutex.** Two concurrent 401s each triggering their
  own refresh will sign the user out. A 401 from `/refresh` means logout, not
  retry.
- **The per-account login limit is looser than the per-IP one.** Counting
  failures against the account being *targeted* is what stops a distributed
  attack on one customer, but a tight limit there lets anyone lock a known
  customer out by guessing badly on their behalf. 15/15min per account against
  20/15min per IP is the compromise.
- **`REMOTE_ADDR` only.** `X-Forwarded-For` is client-supplied, so trusting it
  by default would let anyone defeat every limit by sending a new value per
  request. Sites behind a proxy opt in through `fmp_app_client_ip`.
- **Registration follows WooCommerce's setting.** It is off by default — and
  was off on the dev site — so this is a real deployment step, now recorded as
  an open dependency in `PLAN.md`. Overriding it would mean the app creating
  users on a store whose owner deliberately turned registration off.
- **HTTPS is required only when the site is already HTTPS.** Enforcing it
  unconditionally would break the plain-HTTP dev site; not enforcing it at all
  would let a real install be downgraded into leaking passwords.

Every failed sign-in returns one identical error. `wp_authenticate`
distinguishes an unknown user from a wrong password, and passing that through
would have made the route an account enumeration oracle.

### Still missing
Password reset, email verification and social sign-in. None were in the plan
for 3.1, but password reset is the one a real store will notice: a customer who
forgets their password has no in-app route back today.

### PHPCS could not be run
The plugin's `composer cs` shells out to a `phpcs` binary that is not installed
on this machine, and its committed `vendor/` holds only the Composer
autoloader. The new files were written to the plugin's conventions — tabs,
docblocks, Yoda conditions, sanitised `$_SERVER` reads — and checked with
`php -l`, but not machine-verified against WordPress-Core.

## The address book, and the two things WordPress does not tell you
Task 3.2 added `GET|PUT /fmp/v1/app/me`. WooCommerce stores exactly **one**
billing and **one** shipping address per customer, so the design's labelled
"Home" address and its "Saved addresses: 2" row are not WooCommerce concepts.
The book is plugin storage, with the default **mirrored into** WooCommerce's
billing and shipping fields so the web account page, order emails and the admin
order screen keep agreeing with the app. The mirror is one-way: the book is the
source of truth, Woo's fields are a derived copy.

Two things bit during the live run and are worth remembering:

### `billing_phone` is the account's phone, not an address's
`/me` returns `user.phone` from `billing_phone`, because that is the meta key
WooCommerce uses for a customer's contact number and the one checkout and order
emails read. The address book also has a per-address `phone`. Mirroring that
onto `billing_phone` meant **saving an address silently rewrote the customer's
contact number**. Postal fields now come from the default address; the contact
phone stays owned by the profile; `shipping_phone` takes the address's, since a
per-delivery contact is a real thing.

The underlying point: WooCommerce's customer meta is a flat namespace shared by
the profile and the address, so any new address store has to decide, per field,
which side owns it.

### A `WP_User` is not a snapshot
`display_name` should follow a rename only when it still looks generated, which
means comparing it against the name it was generated *from*. Holding
`get_userdata()` across the write does not work: `WP_User`'s magic getters read
through the user meta cache, and `wp_update_user()` refreshes that cache, so
the "before" object hands back the **new** values a moment later. The fix is to
copy the fields out as plain strings first. Anything else that needs a
before-and-after around a user write has the same trap.

### Address validation belongs to WooCommerce
`WC()->countries->get_address_fields( $country )` already knows what each
country requires — the US wants a state and a ZIP, the UK a postcode but no
state, the UAE neither, Bangladesh a state but no postcode. Hard-coding those
would be wrong in most of the world. Its field labels are localised too, so a
US customer is told "ZIP Code" rather than "Postcode".

One API wrinkle: `WC()->countries->get_states( $country )` returns **`false`**,
not an empty array, for countries with no state list.

### The address screens do not exist in the design
Checkout's **Change** button and the Account screen's **Saved addresses** row
are both `toast()` stubs — `'Address book opens here'`. Agreed to draw the list
and the add/edit form to match the app's existing design language, now tasks
3.7 and 3.8.

## The design has no auth screens, and never did
Its ten screens are home, menu, product, cart, checkout, success, orders,
order, account and wishlist. There is no sign-in, no register, no password
screen. The account screen assumes a signed-in customer — "Richard Davis" is
hard-coded — and its **Log out** is a `toast('Logged out (demo)')` stub, as are
**Edit profile**, **Saved addresses**, **Payment methods** and **Help**.

So task 3.3's screens, like the address screens before them, are drawn from the
design's own vocabulary rather than copied from it: `page` background, 16px
gutters, `field` input fill with a `line` hairline, brand red only on focus and
error, and the full-width 48px call to action from checkout. The design's
account screen does use a full-width button (`width: calc(100% - 32px)`), which
is why the empty state's **Sign in** is full width too.

Worth remembering when the remaining stub rows come up in task 3.7: the design
shows what each row *says*, never where it goes.

## Validate like the server, not more strictly
`AuthValidation` mirrors the plugin's rules — eight characters, a password that
is not the email address — and deliberately stops there. A client that rejects
input the server would have accepted is a worse failure than one that lets the
server have the last word, because the customer has no way to argue with it.
The email pattern is loose for the same reason: the real grammar is not worth
encoding, and a false rejection is unrecoverable from the user's side.

The one place the app is **stricter** than the API is registration requiring a
first and last name, and that is not stylistic: WooCommerce requires both on
every address, and the design's checkout requires a full name, so an account
without them would just be asked again at the first order.

## A 429 is not a retryable error
`ApiException.isRetryable` deliberately excludes 429. It will succeed
eventually, but not now, and offering an immediate "Try again" to a
rate-limited customer just spends another attempt against the limit. The
plugin sends the remaining window as `data.retry_after`, so the banner says how
long to wait instead. `data.field` is lifted the same way, for the address form
in task 3.8.

## Running on physical devices
Both platforms needed configuration that neither simulator nor emulator ever
exercises, so none of it surfaced until a real device was attached.

### Android could not reach the network at all
Android has blocked cleartext HTTP by default since API 28, and the dev site is
plain HTTP on the LAN, so every request failed before leaving the device.
Fixed with a network security config under **`android/app/src/debug/`**, which
compiles into the debug build alone — release builds keep Android's HTTPS-only
default. It is deliberately not scoped to the dev machine's address: the config
matches domains, not CIDR ranges, and the LAN IP changes between networks, so
pinning it would only break on the next move. The build type is the boundary
that matters.

### A release build would have had no network permission
Flutter's template declares `INTERNET` only in the **debug and profile**
manifests, which is enough for hot reload. The app is a client for a WordPress
backend, so it now declares it in the main manifest too. This would not have
shown up until the first release build in Phase 13.

### `com.foodmenu` is owned by one specific Apple team
Signing for a physical iPhone failed with *"The app identifier com.foodmenu
cannot be registered to your development team because it is not available"* on
team `FAAHP7377L`, and **succeeded on `M34L8S85ZF`**. A two-segment identifier
this generic is widely contested, so this is not a free choice: **device builds,
TestFlight and the App Store all require team `M34L8S85ZF`**, now set as
`DEVELOPMENT_TEAM` in the Xcode project. Anyone building on another account
will have to change the bundle ID, which has App Store consequences — worth
knowing before task 13.2 (release builds and signing).

### What each target can actually verify
| | Simulator / emulator | Physical Android | Physical iOS |
|---|---|---|---|
| Layout and theming | yes | yes | by eye only |
| Typed input, real keyboard | no | **yes**, via `adb shell input` | no |
| Screenshots from CLI | `simctl io` | `adb exec-out screencap` | **none** |
| Platform autofill | no | **yes** | by eye only |

Physical Android is the only target that can be driven end to end from a
terminal, so it is where the interactive states belong. There is no CLI
screenshot or input API for a physical iPhone, so iOS visual checks are either
the simulator or a human looking at the device.

### `adb shell input text` is not reliable
It silently drops and duplicates characters in longer strings, and the
device-side shell eats `#` unless the literal is single-quoted
(`adb shell "input text 'A@2020##'"`). A mangled email produced a genuine 401
that looked exactly like an app bug. If a login fails unexpectedly, **read the
field back** — tap the reveal icon on the password — before suspecting the code.
Typing character by character with a short sleep is the reliable form.

## A debug build will not launch from the iOS home screen
Tapping the app icon on a physical iPhone shows a black screen reading *"In
iOS 14+, debug mode Flutter apps can only be launched from Flutter tooling,
IDEs with Flutter plugins or from Xcode."* The Dart code never runs.

This cost real time, because it is indistinguishable from a broken app: the
screen is not the app's own error state, so "no products, could not reach
server" looked like a networking fault when nothing was running at all. Worse,
`xcrun devicectl device process launch` **reports success** for a debug build
and the process genuinely exists — it is just sitting on that placeholder. Do
not treat a successful launch command as evidence the app is running.

**Use `flutter run --profile` for anything on a physical iPhone.** A profile
build launches from the home screen like a normal app.

## iOS needs two separate permissions to reach a LAN server
`NSAllowsLocalNetworking` only relaxes App Transport Security. Since iOS 14 a
connection to a local-network address *also* needs the **Local Network privacy
permission**, which requires `NSLocalNetworkUsageDescription` in `Info.plist`.
Without a purpose string the system denies it outright, **silently, with no
packets leaving the device** — so the server sees nothing and there is nothing
to debug from either end. Simulators do not enforce it, which is why the app
worked there for weeks.

The key is now set. It costs production nothing, because the prompt is
triggered by actually touching the local network rather than by the key
existing, so a build pointed at a public HTTPS host never asks.

Honest caveat: adding it did **not** by itself make the handset reach the LAN
dev site. The symptom was resolved by pointing the app at the live HTTPS site
instead, so the residual LAN-on-iPhone problem is unproven — most likely stale
privacy state from the installs that predated the key. The key is correct
regardless, which is why it stays.

## Prove the app is running before debugging the network
Three separate false trails came from measuring the wrong thing:

1. PHP's built-in server **does not log requests handled by `router.php`**, so
   the access log shows only static files and makes a working REST API look
   silent. A one-line `muplugins_loaded` logger writing `REMOTE_ADDR` and
   `REQUEST_URI` gives ground truth.
2. An ATS experiment that "proved" ATS was innocent had actually run on a debug
   build that was never executing.
3. `adb shell input text` corrupting an email produced a genuine 401 that
   looked exactly like an auth bug.

The order that works: confirm the app is *running*, then that its packets
*arrive*, then look at the response. Checking Safari on the same handset
separates network from app in one step.

## Testing targets, after the live site was opened up
`https://radiustheme.net/demos/food-menu` runs the merged Pro plugin over
HTTPS, which makes it the **only practical target for a physical iPhone**: a
public HTTPS host needs neither cleartext ATS nor the Local Network permission.
It is seeded to mirror the local site — 16 products, 6 categories, 7 tags, one
variable product, one out of stock, three on sale, and two banner posts in
`app-banners`.

Note it began as a **non-WooCommerce** install, which usefully exercised the
fallback paths: registration fell back to `wp_insert_user`, and the address
endpoints returned a clean `503 fmp_app_woocommerce_missing` rather than
crashing. WooCommerce is installed there now.

## A dio QueuedInterceptor cannot retry its own request
The obvious shape for refresh-on-401 is a `QueuedInterceptor`, so dio
serialises the callbacks and a burst of 401s cannot each start a refresh. It
deadlocks. `dio.fetch` re-enters the interceptor chain, so the replayed
request's callbacks queue behind the error handler that is still waiting for
them. The test hung for its full 30-second timeout rather than failing.

`AuthRefreshInterceptor` is therefore a plain `Interceptor`, and
deduplication lives where it belongs: a single-flight future in
`AuthController.refresh` that every caller awaits. The retried request carries
an `extra` marker so a second 401 gives up instead of looping.

That split is worth keeping in mind generally — the interceptor handles *one*
request, the controller owns what is true for the *session*.

## Reading auth state synchronously races the keychain
`AuthInterceptor` originally read the access token synchronously. At a cold
start the session is still being read back from secure storage, so every
request made in that window went out unauthenticated — silently, and only on a
real launch, which no widget test reproduces.

`readToken` is async now and awaits the controller's restore before deciding
there is no token. The cost is that early public requests wait a few
milliseconds on a keychain read; the alternative is a first authenticated
request that fails for no visible reason.

## Store token expiry as an absolute time
The server sends `expires_in` — a lifetime in seconds. Persisting that is
useless: the app may be closed for days, and on restore the number says nothing
about whether the token is still good. `AuthTokens` resolves lifetimes against
the clock at issue time and `TokenStore` writes the resulting absolute
timestamps.

## A serialized meta list cannot be amended safely
Task 3.5 started out storing the wishlist as one serialized list in user meta,
which is how `_fmp_app_addresses` works. That is fine for an address book —
the app holds the whole list and PUTs it back — but wrong for a heart, which is
tapped one dish at a time and fast. Two taps 200ms apart are two requests that
both read the old list; the second write discards the first favourite, and the
customer sees a filled heart that is gone on refresh.

Compare-and-swap was the obvious fix and does not work. `update_user_meta()`
takes a `$prev_value`, but applies it under `! empty( $prev_value )`:

```php
if ( ! empty( $prev_value ) ) {
    $where['meta_value'] = maybe_serialize( $prev_value );
}
```

An empty array is `empty()`, so the guard is silently skipped exactly when the
previous value is the empty list — the first-favourite case, which is the one
that races. Nor does WordPress offer any other atomic amend for a serialized
value, and `add_metadata` is reached before the `$prev_value` clause when no
row exists yet, so two simultaneous first writes create two rows.

**Use a repeated meta key instead.** One row per item makes adding a single
INSERT and removing a single DELETE-by-value, so there is no read-modify-write
and nothing to guard. Ten simultaneous adds from an empty wishlist kept all
ten. Two further things come free: `umeta_id` is monotonic, so insertion order
needs no stored timestamp, and `delete_user_meta( $id, $key, $value )` deletes
*every* matching row, so a duplicate left by a race disappears on the next
removal.

The trade is that `get_user_meta()` primes the whole user-meta cache, so N rows
load whenever anything touches that user's meta. At a 100-item cap that is
negligible. Reach for this pattern whenever single items are written
independently; keep the serialized list when the client always owns the whole
collection.

## Hydrate through `rest_do_request()`, not a second serializer
The wishlist screen draws the same dish cards as the menu, so the endpoint has
to return products, not IDs. Writing a product serializer in the plugin would
have meant a second payload shape to keep in step with the Store API's — and
it would have missed the `food-menu-pro` extension block that task 2.7 added.

Dispatching the Store API's own route internally avoids both:

```php
$request = new WP_REST_Request( 'GET', '/wc/store/v1/products' );
$request->set_query_params( [ 'include' => $ids, 'orderby' => 'include', … ] );
$response = rest_do_request( $request );
```

`include` + `orderby` → `include` maps to `post__in`, so the Store API returns
the dishes in the order they were asked for and nothing needs re-sorting in
PHP. `per_page` tops out at 100, which is why the wishlist cap is 100 — a full
wishlist hydrates in one pass. The products route takes no nonce (only the
cart routes do), so an internal dispatch needs no special handling.

## The Store API hides out-of-stock products when the store says to
`ProductQuery` checks `woocommerce_hide_out_of_stock_items` and, when it is
`yes`, adds `AND wc_product_meta_lookup.stock_status NOT IN ('outofstock')`.
It is `no` on the dev site, so this does not show up in local testing.

It matters for the wishlist: favouriting an out-of-stock dish is allowed and is
rather the point, but on a store with that setting on, such a favourite will
not come back from hydration — the same as it not appearing in the menu. The
behaviour is consistent either way; just do not read a missing wishlist item as
a bug without checking the setting first.

## Riverpod retries a failed provider build, and it is not always wanted
Riverpod 3 retries any provider whose `build()` throws, with exponential
backoff, unless the provider says otherwise. Three consequences, all of which
showed up in task 3.6:

- `.future` **never completes with the error**, because the provider is still
  trying. Anything awaiting it hangs rather than failing.
- The timer keeps firing while the customer looks at the error screen, so an
  explicit "Try again" button competes with a retry already in flight.
- A widget test that renders the screen fails with *"A Timer is still pending
  even after the widget tree was disposed"* — which points at the widget, not
  at the provider three layers down that is quietly retrying a network call.

That last one is the tell. When a test that never mentions a provider starts
failing on a pending timer, look for a provider it pulls in transitively whose
build is failing — in this case the Account screen reached the wishlist for a
count, and the wishlist had no repository override.

Switch it off per provider where the UI owns recovery:

```dart
AsyncNotifierProvider<WishlistController, List<Product>>(
  WishlistController.new,
  retry: (retryCount, error) => null,
);
```

Keep the default where a silent recovery is genuinely better than an error
state — a read-only feed that nothing awaits, for instance.

## Optimistic writes need the load awaited, not skipped
The obvious shape for an optimistic toggle reads the current value, flips it,
then calls the server:

```dart
final current = state.value;
if (current == null) return; // ← drops the tap
```

`state.value` is null while the first load is in flight, so that guard silently
ignores the tap — during exactly the window when the customer is first looking
at the screen. `await future` instead: the tap waits for the load and then
applies, and the only cost is that one tap takes as long as the load it was
already waiting on.

The same function should revert to **the whole previous list**, not to the
inverse of the flip. Reverting by flipping back assumes nothing else changed
in between, which is false as soon as two writes overlap.

## A heart inside a tappable row needs no manual gesture handling
`DishRow` and `DishCard` are each one big `InkWell`, and the heart is another
`InkWell` inside them. Flutter's hit testing gives the gesture to the innermost
one, so tapping the heart saves the dish **without** also opening it, and no
`GestureDetector` juggling or `stopPropagation` equivalent is needed — the
design's own `e.stopPropagation()` has no counterpart here. Worth a test
anyway, because a later layout change that moves the heart out of the inner
subtree would silently restore the double action.

## The design's pixel values are ratios of the design's own viewport
The supplied design is drawn at 390pt wide and its components carry fixed
pixel sizes — the promo banner is a `330x160` card holding a `170`-wide copy
column and a `170`-wide artwork. Transcribing those numbers into Dart as
constants looks faithful and is not: the Flutter card is a *fraction of the
viewport*, so on a 360dp phone it is ~319pt and two independently-stated
widths that fit at 330 start overlapping.

That is exactly how the banner shipped broken in task 2.5 — a `width: 180`
copy column and a `width: 150` artwork, each reasonable alone, overlapping by
28.8pt on a real phone.

Two habits that prevent it:

- **Convert the design's pixels to ratios of the design's own frame**, then
  multiply by the real size. `_BannerMetrics` in `banner_carousel.dart` is the
  worked example.
- **Derive the second measurement from the first** rather than stating both.
  The copy column is now `artworkLeft - padding - gutter`, so it cannot drift
  away from the artwork no matter how the card is sized. Floor it at zero: a
  width derived by subtraction goes negative before it goes small.

Also note which design behaviours depend on the fixed width. The banner's copy
is *meant* to overlap its artwork by 20px, hidden by a 60px rounded left edge
curving away under the text. That is only true at 330pt, so it was dropped in
favour of stopping the copy short.

## A layout bug below a certain width needs a test that sets the width
`flutter test` pumps at an 800x600 surface by default — wider than any phone,
and wide enough that the banner's two hard-coded widths never collided. Every
banner test passed while the card was visibly broken on a device.

```dart
tester.view.physicalSize = const Size(1080, 2400);
tester.view.devicePixelRatio = 3;
addTearDown(tester.view.reset);
```

Neither failure mode throws, either: a `Stack` draws one child over another
without complaint and `BoxFit.contain` is a legal fit, so there is no overflow
banner to catch and `tester.takeException()` stays null. Assert on geometry
instead — `tester.getRect(...)` on the two widgets and compare edges.

Widget tests that only check *presence* ("the title is on screen") will pass
through this entire class of bug. Where a layout has a constraint worth stating
— this must not cover that — state it as a measurement.

## A FormField keeps its last error until something re-validates it
Two related warts, both found by using the app rather than by a test.

**A corrected field keeps complaining.** Flutter's `FormField` holds the
message from the last `validate()` call, so after a failed submit the error
stays on screen while the customer fixes the input — and only clears on the
*next* submit. On the reset screen that meant "The code is six digits."
sitting under a code that was now six digits.

**A server error outlives the input it described.** Where a validator reports
something the server said — a rejected postcode, a wrong password, a spent
reset code — editing the field does not make that message any less visible,
and it is now describing a value that no longer exists.

One fix covers both:

```dart
Form(
  key: _formKey,
  autovalidateMode: AutovalidateMode.onUserInteraction,
  onChanged: () {
    if (_error != null) setState(() => _error = null);
  },
  ...
)
```

`onUserInteraction` re-runs the validators as the customer types, but only
after they have interacted, so a pristine form does not open covered in red.
The `onChanged` drops the held server error, which the validators read —
without it they would keep returning the same message on every keystroke.

Applied to the reset, change-password, change-email and address forms.

## Setting state does not update the widgets you are about to ask
A validator that reads screen state cannot be re-run in the same turn that
sets it:

```dart
setState(() => _error = error);
_formKey.currentState?.validate();   // asks the OLD widgets
```

`validate()` walks the `FormField`s currently mounted, which still hold the
previous build's validators. Schedule it instead:

```dart
WidgetsBinding.instance.addPostFrameCallback((_) {
  if (mounted) _formKey.currentState?.validate();
});
```

Hit twice — in the address form and again in both account-security forms —
because it looks correct and fails silently: the call runs, finds nothing
wrong, and the message simply never appears.

## Take the messenger before you pop
```dart
Navigator.of(context).pop(true);
ScaffoldMessenger.of(context).showSnackBar(...);  // throws
```
After the pop this route's context is defunct, so the lookup fails. Capture
`ScaffoldMessenger.of(context)` into a local **before** popping and call
`showSnackBar` on that — it belongs to an ancestor that outlives the route.

## Reusing server code means matching how it was called, not just what it takes
Task 4.2 hands add-on selections to the website's own `AddonFields` so the
cart entry it builds is identical to the one the web page makes. That is the
right instinct, but the method does not only take data — it takes data in the
shape its *original caller* produced, and that caller was an HTML form.

`get_checkbox_options_data()` matches with
`esc_html( $option['label'] )`. The web form posts the already-escaped text
from the rendered page, so the comparison lines up. Passing the raw stored
label does not: `Medium 12"` never matches `Medium 12&quot;`.

Nothing errored. The option simply was not found, so the dish went into the
cart at base price with the selection recorded nowhere. It surfaced as a total
that was 100 minor units short of what the test expected.

Two lessons worth carrying into the rest of Phase 4:

- When calling into code written for a form, **read what the form sent**, not
  just the parameter names. Escaping, 1-based counters and string suffixes are
  all part of the contract.
- **Assert on a computed total, not on "it worked".** A line that adds would
  have passed every presence check. Only the arithmetic caught it.

The sibling method is the opposite — `get_dropdown_options_data()` wants
`html_entity_decode( $label ) . '-' . $oneBasedPosition`. They look like they
should be the same and are not, which is now written down in the plugin's own
notes so nobody unifies them.

## Order date and time are stored in the site's display format, not ISO
This one would have shipped silently. The checkout stores `fmp_{type}_date` and
`fmp_{type}_time` as the **site's own `date_format` and `time_format`** —
`November 10, 2026` and `1:00 pm` on the dev store — because the web checkout's
inputs submit `fmParams.fm_date_format`/`fm_time_format`, and the Store API
checkout extension saves whatever string it is given with no validation at all.

Slot limits then count by matching those strings. So an app that sent
`2026-11-10` and `13:00` would have produced orders that:

- no slot limit counted, because nothing matched;
- the admin order column and the kitchen monitor rendered unlike every order
  placed on the web.

Nothing would have errored. `/app/slots` therefore returns `date_value` and a
per-slot `value` holding the exact strings to submit, and the Dart side is not
allowed to format its own.

The reverse holds when *reading*: the admin schedule screen writes 24-hour
times while the checkout submits 12-hour ones, so one slot can hold both
`13:00` and `1:00 pm`. Counting is keyed on **minutes since midnight** so the
two are one slot, and the date is matched against both formats.

## The web timepicker offers a time the availability check then refuses
`applyScheduleBounds()` sets the picker's `maxTime` to the day's last closing
time, inclusive, so a window of `11:00`–`13:00` offers `13:00`. But
`is_time_within_schedule()` accepts `t >= start && t < end`, so the AJAX check
answers "We are not open at this time" for the very time the picker just
offered.

`/app/slots` follows the check, not the picker: times step while `t < end`, so
`13:00` is never offered for that window. Worth reporting upstream as a website
bug rather than quietly reproducing it in the app.

A related divergence, chosen on purpose: the web picker lays one grid across
the whole day from the first opening time and then disables the gaps, so at an
interval that does not divide the gap it can miss a later window's own opening
minute — windows of `11:00`–`13:00` and `18:00`–`19:30` at 45 minutes offer
`18:30` but not `18:00`. The endpoint starts each window on its own minute,
which `is_time_within_schedule()` accepts.

## Timed products only ever asked about now
The whole timed-products feature evaluates its rules against `current_time()`:
`check_single_condition()` compares the rule to today's date, this minute and
this weekday. Nothing in the plugin could ask whether a dish is servable at
some *other* moment, which is exactly what a slot list needs — otherwise a
customer can preorder a breakfast-only dish for three in the afternoon.

Agreed before building: evaluate the same rules at the slot's own moment. The
method took an optional timestamp, with **null preserving every existing
caller byte for byte**, and `TimedProducts::unavailable_at()` became the public
way in. `fmp_timed_products_behavior` is deliberately not consulted there —
that setting decides whether the *menu* hides or greys out a dish unorderable
right now, which says nothing about whether the kitchen can serve it tomorrow.

Checked at the boundaries: a 07:00–11:00 rule leaves 11:00 available and blocks
11:01, because the plugin's own comparison is inclusive at both ends.

## Per-product slot limits stop counting when slot limits are switched off
`_fmp_slot_limit_exempt` is written to **every** order placed while
`fmp_enable_order_slot_limits` is off, and the combined per-product query
excludes exempt orders. So a store that uses per-product order limits but not
slot caps counts nothing toward those limits — the per-product feature has its
own switch and looks independent, but is not.

`/app/slots` reproduces this on purpose. The checkout's own validation
(`validate_product_limits_checkout`) uses the same query, so an endpoint that
counted more honestly would mark slots unavailable that the checkout then
happily accepted, which is worse than agreeing with it. Flagged on the PR as a
plugin bug to fix in its own change.

## A settings key must be registered in PHP or it is wiped on every save
The free plugin's settings save is a whole-option rebuild: it walks
`Fns::fmpAllSettingsFields()` and writes `$data[$key]` for each registered
field, then `update_option()` with that array. Five schedule keys are explicitly
preserved; everything else not in the registry is **dropped**.

So adding a setting is two changes in two repos, and skipping either one is
worse than doing nothing:

- registered in Pro (`PickupDeliveryFns::settings_field()` and friends), or the
  value is written back empty every time an admin presses Save;
- rendered in the free plugin's React section, or there is no way to set it —
  and a registered-but-unrendered key is posted empty by `buildFormData`,
  which posts the whole settings state.

## The free plugin's built assets cannot be reproduced
`tlp-food-menu` commits its built `assets/js/*.min.js` but has **no
`package-lock.json`**, so a fresh checkout cannot rebuild them as they are:

- `npm install` fails on a peer conflict (`date-fns@4` against
  `react-day-picker@8`, which wants `^2 || ^3`) — `--legacy-peer-deps` gets past it;
- `npm run prod` then fails because webpack 5.112 rejects `webpackbar@5.0.2`'s
  ProgressPlugin options — pinning webpack to 5.89 locally builds;
- and a build from **pristine source** already rewrites 13 asset files, with
  `admin-settings.min.js` alone growing ~18KB with no source change at all.

So a three-field settings change cannot be shipped with its asset without
dragging ~18KB of toolchain churn into that file plus twelve other rewritten
files. Task 5.2's free PR therefore commits source only and says so; the asset
is left to whoever owns the release toolchain. Anything needing a free-plugin
asset rebuild should expect the same, and a lockfile is the real fix.

## Branch selection does not reach the Store API
The free plugin scopes the menu to the chosen branch in two places —
`FoodLocation::filterByLocation()` on the `rt_fm_sc_query_args` filter, for
shortcodes, and `FoodLocation::filterShopByLocation()` on
`woocommerce_product_query`, for the shop page. Both read the branch from a
**`fmp_location_id` cookie**, and both add the same `tax_query`: products in
this location, **OR** products with no location at all.

The app browses through `wc/store/v1/products`, and the Store API builds its
own query. It does not fire `woocommerce_product_query`, and it has no cookie.
So today, passing a branch to the app's API changes the hours and the slots but
**not which dishes come back** — every product from every branch is listed.

This makes task 5.5 ("branch selection, persisted and applied to menu and cart
requests") impossible in Dart alone, and setting a cookie from the client is
not the fix either: the Store API would still not consult it, and the app has
no business pretending to be a browser. The work belongs in Pro's Store API
layer — a product-query filter honouring a branch parameter, mirroring the
free plugin's `tax_query` including its "no location means everywhere" arm.
Agree it before 5.5 starts.

Related, and already handled: the cart is validated against the branch
(`validateCartLocation()` removes items belonging to another one), so switching
branch can empty a cart. The app has to expect that rather than assume its
local cart survives a branch change.

## An order records its branch by name, not by id
`FoodLocation::location_update_meta()` stores **both** `fmp_location_name` and
`fmp_location_id` on the order, but the per-slot counting queries match on
**`fmp_location_name`** — `PickupDelivery::get_slot_order_count()` and
`get_combined_slot_order_ids()` both look up the term and compare its `name`.
`/app/slots` does the same, because agreeing with the checkout matters more
than being tidy.

So an order placed by the app must carry the branch's **name**, spelled exactly
as the term is, or it will not count against that branch's slot limits. Renaming
a branch in WordPress therefore orphans the slot counts of every order already
placed against it — worth knowing before anyone renames one, and an argument
for fixing the plugin to count on the id at some point.

## Two bugs found on the food location screen
Both were in the way of task 5.3 and are fixed in food-menu-pro#16.

**Coordinates were never saved.** The location term screen renders Latitude and
Longitude, defaults them to Googleplex (`37.4224428, -122.0842467`) when empty,
and feeds them to a map preview — but `location_save_meta_field()`'s whitelist
did not include them, so `filter_input_array()` never read them and every value
an admin typed was dropped on Update. Fixing the save made the fake defaults
dangerous rather than merely odd: with saving working, pressing Update would
have written a California coordinate into every branch. Both the save and the
defaults are fixed, and the fields no longer hide behind the Google Maps
switch, since coordinates are a fact about the store rather than a map feature.

**The address textarea corrupted its own value**, escaping element content with
`esc_attr()` instead of `esc_textarea()` and printing it on its own indented
line. Each save round-tripped more leading whitespace and another layer of
entity escaping, so `&` became `&amp;` and then `&amp;amp;`. Fixed at the
source; `BranchesApi` also decodes and trims on read to clean existing rows.

Worth remembering for the other `fmp_loc_*` fields: that whitelist is the only
thing that saves them, so a field added to the markup and not to the list looks
completely normal and silently does nothing.

## `filter_input_array( INPUT_POST, … )` cannot be tested from the CLI
It reads the real request, not `$_POST`, so assigning `$_POST` in a script and
calling the handler proves nothing — it returns null and the handler quietly
does nothing, which looks exactly like the bug it was meant to prove fixed.

The coordinate fix above was verified through a **real admin POST**: log in to
`wp-login.php` with curl keeping a cookie jar, fetch
`term.php?taxonomy=tpl-food-location&tag_ID=<id>`, scrape `_wpnonce`, then post
to `edit-tags.php` with `action=editedtag`. Reverting the file and re-posting
showed the values being dropped; restoring it showed them persisting. That
round trip is the only honest check of any `filter_input`-based save.

## A Store API cart line reports the variation id, never the parent
`/app/slots` takes the cart so it can apply per-dish order limits and
timed-product rules — both of which are set on the **parent** dish. But a
Store API cart item's `id` is the *variation* id for a variable product, and
the response carries no parent anywhere: checked by adding a Build Your Pizza
variation to a real cart, which came back as `id: 28` with parent 27 nowhere
in sight.

So a cart holding a large pizza silently missed the cap set on the pizza. The
client cannot fix this — it has no way to learn the parent — so the server
resolves a variation to its parent on the way in, and two variations of one
dish sum against the one cap. Fixed in food-menu-pro on `mobile-app`.

## Two Riverpod traps, both of which fetched the same slots twice
Found by a test that counted calls, not by watching the screen — the duplicate
request was invisible in the UI.

**A `ref.watch` after an `await` registers late.** `slotsProvider` awaited the
order types and *then* watched the cart and the choice. The dependency is
registered when the body resumes, and the provider is rebuilt when it settles,
so the server was asked twice for one cart. Every watch now happens before any
await — and better, the whole request is one value object.

**A map is never `==` to an equal map.** The cart was published as
`Map<int,int>`, so every emission from the cart controller looked like a
change and re-triggered the fetch. It is published as the encoded string
instead, which compares by value and is also exactly what the request needs.

The general shape: **give an async provider one comparable key.** `SlotRequest`
holds the type, the date and the encoded cart, and can only change when the
answer would.

## Running it found what 54 tests could not
The tests all passed against a store whose schedule had a handful of slots. On
the real device, pointed at a store open all day at a half-hour interval, the
wrapped chip list ran to nearly forty slots down the screen and pushed the rest
of the checkout out of sight.

The design draws a single scrolling row, which is bounded whatever the store's
hours — and the reason I had moved away from it (a delivery window label is too
wide to sit beside another at 320pt) does not apply in a scroller, where every
chip gets its natural width. The widget test still guards the narrow case; it
simply asserts no overflow rather than a wrapped layout.

Worth remembering when picking fixtures: a schedule with four slots is not a
realistic store, and the layout only breaks at a realistic one.

## The Store API runs a plain `WP_Query`, so `pre_get_posts` reaches it
The branch gap from task 5.3 turned out to have a clean fix. WooCommerce's
`StoreApi\Utilities\ProductQuery::get_results()` builds its args and then runs
`new \WP_Query()`, so `pre_get_posts` fires for every Store API product
listing, search and collection-count. Pro hooks that, reads the branch from an
`X-FMP-Branch` header and merges in the free plugin's own `tax_query`.

Two details that make it safe:

- **The route comes from `rest_pre_dispatch`**, not from sniffing
  `REQUEST_URI`, so "is this the Store API" is exact and the same header on
  `wc/v3` or a staff route is ignored. Verified: `wp/v2/posts` is unaffected.
- **Merged under `AND`**, so a category filter and the branch both hold. A
  category of three burgers, one filed to another branch, correctly returns
  two — and that test only means anything because one of them is filed
  somewhere; with all three "sold everywhere" the merge looks right while
  doing nothing.

## A header is a better carrier than a parameter for a cross-cutting scope
The branch has to reach the menu, the search, the collection counts and the
cart. As a query parameter it would have to be threaded through every call
site, and the one that was forgotten would silently return another branch's
dishes. As a header set by an interceptor it cannot be forgotten.

The cost is that **requests become indistinguishable to a cache**: two
branches produce the same URL. So everything scoped by the branch watches
`activeBranchIdProvider` as a cache key even though it does not use the value.
That is a comment on four providers rather than a mechanism, and it is the
part most likely to be dropped by someone tidying up.

## A provider the network layer awaits must never fail
`selectedBranchProvider` is read by an interceptor before every request. Two
things follow, and a test that simulated an unreadable keystore found both:

- **It cannot enter an error state.** A throwing store has to mean "no branch
  chosen", or the first menu load hangs behind a keychain problem.
- **It cannot retry.** Riverpod retries a failed build with a growing backoff;
  with the interceptor awaiting it, that holds every request rather than
  letting the app run unscoped. The test timed out at thirty seconds, which is
  what the backoff looks like from the outside.

The same reasoning already applies to the cart token, and is worth applying to
anything else the interceptors come to depend on.

## A bottom sheet from a shell branch comes up under the shell's own overlay
The branch picker was shown with `showModalBottomSheet(context)` from the menu
tab, and the floating cart bar drew **over** it, hiding the second branch. The
shell paints that bar in a `Stack` above its `navigationShell`, so a sheet
pushed onto the branch's own navigator is below it. `useRootNavigator: true`
fixes it.

Only visible by running it: the widget test pumps the sheet without the shell
around it, so there is no cart bar to be covered by.

## A widget test's text is not the app's text
`flutter test` renders every glyph in a fallback typeface unless a font is
loaded explicitly, and that typeface is **wider** than Plus Jakarta Sans. The
whole suite had therefore been measuring layout against a font the app never
uses.

Found by pumping the real app at a real phone width for the first time. Two
rows reported overflow at 390dp:

```
RenderFlex overflowed by 51 pixels   product_detail_screen.dart:765  (the add bar)
RenderFlex overflowed by 34 pixels   reviews_section.dart:235        (_Message)
```

Both looked like genuine layout bugs — the add bar's was with nothing more
exotic than `Add to cart` and `$3.25` in it. Loading
`assets/fonts/PlusJakartaSans-Variable.ttf` through a `FontLoader` and pumping
the identical tree: **neither overflows**. The 51 pixels were the fallback
font's.

The error runs the other way too, and that direction is the dangerous one: a
row that only just fits under the fallback font passes a no-overflow test
while being broken in the app. Task 8.4's *"a long slot label does not
overflow a narrow phone"* and every test like it were weaker than they read.

`test/flutter_test_config.dart` now loads the font before any test runs — it is
the one hook that covers every test file. **All 974 existing tests passed
unchanged with it**, which is the expected direction: they had been passing
with less room than the app really has.

The general lesson: a widget test can only answer "does this fit?" if the font
is the shipped one. Presence assertions were never affected; measurements
always were.

## Riverpod refreshes its scope during a build, twice over an order
Driving the real app from screen to screen trips a debug-only framework
assertion that no single-screen test had ever produced:

```
setState() or markNeedsBuild() called during build.
The widget on which setState() was called was: UncontrolledProviderScope
```

Two different routes to it, both ending in
`_UncontrolledProviderScopeState.scheduleRefresh`:

**1. Popping a route with a provider that went dirty behind it.** Adding to
the cart from the dish screen invalidates the cart providers the menu screen
behind it is watching. Popping flips that subtree's `TickerMode` back on, and
`ConsumerStatefulElement._updateTickerMode` answers by resuming the paused
subscription **from inside `didUpdateWidget`** — a provider flush mid-build.

**2. `ref.watch` on a derived provider whose chain went dirty unwatched.**
`_Header.build` in `checkout_screen.dart` watches `slotsProvider`. Re-opening
the checkout after the cart changed makes that first `watch` flush
`cartItemsProvider` → `slotRequestProvider` → `slotsProvider` during the build
that is watching it, and a provider in the chain invalidates itself.

**Neither is the app misusing riverpod.** There is no app frame between
`markNeedsBuild` and riverpod's own code in case 1, and case 2 is a
`ConsumerWidget` calling `ref.watch` in `build`, which is the documented way to
use it. A plain `ProviderScope` wired exactly as `main.dart` wires it
reproduces both, so it is not an artifact of the test harness either.

Riverpod catches these in `runBinaryGuarded` and hands them to the **zone**
rather than to `FlutterError.onError`, so `tester.takeException()` cannot
reach them — which is why `journeyTest` filters them in a zone instead. The
match requires `scheduleRefresh` on the stack, a frame app code cannot
produce: a widget of the app's own calling `setState` during build has its own
`State` there instead, and still fails the test.

Both are `assert`s, so they are stripped from a release build. In debug they
log on ordinary use — every add to the cart from a dish, every return to the
checkout after changing the cart.

**Resolved in task 11.3, and by upgrading rather than by writing app code.**
Confirming case 1 against upstream was the first step listed here, and it
answered the whole thing: flutter_riverpod had already fixed both, across
3.4.0 ("flushing a provider inside Widget lifecycle"), 3.4.2 ("a different
source of `markNeedsBuild` error") and 3.5.0 ("resuming a consumer with a
diamond-shaped provider dependency graph" — case 1 precisely). The guess
recorded above, that the fix was to stop `_Header` watching `slotsProvider`,
would have been **the wrong change**: nothing in the slot chain calls
`invalidateSelf`, the header is a `ConsumerWidget` watching in `build`, and
the shape it was blamed for is the documented way to use riverpod. It would
have moved the symptom and left the cause.

The general lesson: when a stack trace has **no app frame** in it, price the
upgrade before designing the workaround. The workaround was estimated at a
provider refactor; the fix was a version number.

## A dependency can lose a feature for you, and say nothing
Task 11.4 swapped 115 imports from `package:flutter/material.dart` to
`package:material_ui/material_ui.dart`. The swap itself was mechanical and
`flutter analyze` was clean on the first pass. The damage was somewhere else
entirely.

**go_router does not take the app's word for which page type to use.** It
looks up the tree for a `MaterialApp` and the lookup is
`findAncestorWidgetOfExactType<MaterialApp>()` — *exact* type. When it finds
neither a Material nor a Cupertino app it falls back, for every route, to
`NoTransitionPage`. Every one of this app's twenty routes is declared with
`builder:` rather than `pageBuilder:`, so every one goes through that lookup.

`material_ui`'s `MaterialApp` is a different class from the SDK's. So the
import swap alone would have taken away every push and pop animation in the
app. Measured on the same journey:

```
go_router 17.5.0 → NAV pages: [NoTransitionPage<void>, NoTransitionPage<void>]
go_router 18.1.4 → NAV pages: [MaterialPage<void>, MaterialPage<void>]
```

**All 985 tests passed either way**, and that is the part worth keeping. Every
test navigates with `pumpAndSettle`, and a cut settles exactly as well as a
transition does — better, in fact. A suite built on `pumpAndSettle` is blind
to the entire category of "the animation is gone", and nothing about the
failure would have shown up until someone used the app.

go_router 18.0.0 migrated to `material_ui` itself and requires Flutter 3.44+,
which 11.3 had just brought in, so the bump goes **with** the swap, not after
it. `route_transition_test.dart` now reads the page types off the live
`Navigator`s and fails on `NoTransitionPage`.

The general lesson: when a framework type is replaced wholesale, the things to
check are not the call sites the compiler finds — it finds all of them — but
the places where **someone else** matches on that type at runtime. A
`findAncestorWidgetOfExactType`, an `is` check, a `runtimeType` comparison or
a registry keyed by type will all compile perfectly and quietly do something
else.

## An SDK upgrade is a feature, and it brings its own work
Task 11.3's fix was a version number — flutter_riverpod 3.5.0 — but 3.4.1
onwards needs Dart 3.12, so taking it meant moving the project from Flutter
3.41.6 to 3.50.0, eight months of stable releases in one step. What that cost,
recorded so the next upgrade is costed properly rather than assumed free:

- **The Android toolchain moved with it.** 3.50 refuses to build under Gradle
  below 9.3.1, and AGP 9 turns the Kotlin DSL deprecations into *errors*, so
  `android { kotlinOptions { ... } }` stopped compiling. Gradle 9.5.0, AGP
  9.3.1 and KGP 2.4.20 — the versions 3.50's own templates generate — with
  `jvmTarget` moved to a top-level `kotlin { compilerOptions { … } }` block.
  The `flutter` tool rewrote `gradle.properties` on its own on the first run,
  adding `android.newDsl=false` and `android.builtInKotlin=false`, which is
  what keeps the existing DSL working under AGP 9.
- **`package:flutter/material.dart` is deprecated**, in favour of the separate
  `material_ui` package. That is 115 imports here and it is **task 11.4**,
  because the two are not interchangeable: `material_ui` ships its own copies
  of every Material widget rather than re-exporting the SDK's, so its
  `ThemeData` is not the SDK's `ThemeData` and the move cannot be made file by
  file. `analysis_options.yaml` carries a deprecation suppression until then,
  and it is the only thing keeping `flutter analyze` quiet.
- **Two of our own defects surfaced**, below and in 11.3's PR. Both had been
  there for months; the newer SDK simply started saying so.

The whole upgrade, including the Gradle fallout and two fixes, was an
afternoon. The workaround it replaced was a provider refactor with no end
state. Price the upgrade first.

## A ListTile in a coloured box has no ink, and nothing said so
The checkout's address sheet drew its rounded white panel with a
`Container(decoration: BoxDecoration(color: …))` and put `ListTile`s inside
it. A tile paints its background and its ink splash on the **nearest Material
ancestor** — which, with a coloured box in between, was the sheet's backdrop,
underneath the box. So tapping an address switched it but gave no feedback at
all, on a sheet whose entire purpose is choosing between two rows.

Flutter 3.50 asserts on the arrangement; 3.41 was silent, and so were 985
tests, because a missing ripple is not something any of them looked for. The
fix is a `Material` in place of the decorated box — it takes the same colour
and `borderRadius`, so nothing about the sheet's appearance changes.

Worth knowing where else this can hide: anywhere a `DecoratedBox`, a
`Container` with a `decoration`, or a `ClipRRect` with a background sits
between a Material and an `InkWell`, `ListTile` or `InkResponse`. The symptom
is always the same — the tap works, the feedback does not — and it reads as a
design choice rather than a bug.

## The add confirmation lands on top of the cart bar
Adding from the dish screen pops back to the menu and shows
`2× Fresh Lemonade added` as a snackbar — which draws over the cart bar the
same add just made appear. A tap on `View cart` lands on the snackbar for the
four seconds it is up:

```
Warning: A call to tap() ... derived an Offset (159.7, 2280.0) that would not
hit test on the specified widget.
```

Only a journey can see this: `cart_bar_test.dart` owns the bar and
`product_detail_*_test.dart` owns the snackbar, and neither has both on screen
at once. It is mild — the customer waits or taps the Cart tab — and it is the
standard Material behaviour for a snackbar over a bottom bar, so nothing is
changed here. Recorded because the next person to see it in a test will
otherwise think the bar is broken. A `SnackBarBehavior.floating` with the bar's
height as its margin is the fix if it is ever judged worth one.

## The plugin repo now carries its own spec for this app
Free 6.0.9 brought `tlp-food-menu/docs/app-feature.md`, written from the plugin
side: Parts A (customer), B (staff), C (app-wide), every row marked free or
Pro, backend-ready or not, and P1/P2/P3, ending in a list of endpoints still
needed. It is the first statement of this app's scope that did not come from
the design or from an audit of the plugins, and it does not agree with
`PLAN.md` in three places — it schedules the staff app, reservations, dine-in
and QR ordering that v1 excludes, it puts coupons and order bumps at P1/P2
where this plan has them at v2, and it asks the app to take the store's logo
and primary colour, which is an open question here answered the other way.

**It was written against roughly pre-Phase-8 state.** Customer orders, tips,
review writing, checkout extra fields, slot limits, ingredients, nutrition,
reorder and the status timeline are all marked not-ready or partly-ready there
and are all done here. Reading it as a to-do list would have redone a phase
and a half of work; reading it as *the plugin side's view of the app* is what
makes it useful. Reconciled into Phase 14 on 2026-11-17: ten tasks taken, six
rulings left in Open dependencies.

## The website's pause guard is on a hook the app never fires
Kitchen Monitor's "pause taking orders" is enforced by
`KitchenMonitorController::block_checkout_if_paused()`, hooked on
**`woocommerce_checkout_process`** and reading `$_POST['fmp_order_time_type']`
with the classic checkout's own date and time fields. `POST
/wc/store/v1/checkout` fires neither the hook nor those fields, so **a paused
store still accepts app orders**, scheduled pause or global, and the store's
pause message never reaches the customer.

This is the third time the same shape has appeared — 8.3 for purchasability,
8.9 for slot validation, now this — and all three were found the same way:
**`add_action`/`add_filter` on a WooCommerce checkout hook, diffed against
what the Store API actually fires.** A feature audit cannot find them, because
the rule has no setting of its own on the screen that matters. Worth running
that same grep once more before release rather than a fourth time after it.
Task 14.2.

## A new plugin feature can be born on the wrong post type
Free 6.0.9 added **Price Label** — optional text like `Small 5.95 | Large 6.50`
shown instead of the price — as `Fns::PRICE_LABEL_META`, a side metabox, and a
`rtfm_food_price_modifier` filter that every free and Pro layout ends in. The
vendor's own doc then asks the app to read `_tlp_fm_price_label` **on
products** (A3.6).

It cannot, and neither can the website in the mode this app requires. The
metabox registers for `TLPFoodMenu()->post_type` — always `food-menu` — and
`Fns::get_price_label()` returns `''` for any other type, while an
`online_ordering` store's items are WooCommerce `product`s (`fmp_source`,
`Options::scProductSource()`). So the feature exists for display-only sites
only, and the app's half of the row has nothing to read until the free plugin
grows the field on a product. **A feature's reach is its post type, not its
filter** — the filter made it look global because every layout honours it.

For the record, the other half of the same pull is app-neutral: Pro's new
Kitchen Monitor work (Sound Alert Statuses, Alarm Mode, the waiting-orders
view) touches only `_fmp_is_new`, the new `_fmp_kitchen_alerted` meta and the
monitor's own stats, none of which any `fmp/v1/app/*` route reads.

## The store's payment set is three gateways, and that deletes a task
Surveyed on the dev store before planning any of Phase 12, by booting WP and
asking `WC()->payment_gateways()` rather than reading the settings screen:

```
bacs    Direct bank transfer   enabled: no    has_fields: no
cheque  Check payments         enabled: no    has_fields: no
cod     Cash on delivery       enabled: yes   has_fields: no
available for the cart: cod        APP_SUPPORTED: cod
```

WooCommerce 11.2.1, and **those three are everything core registers here**.
Neither Food Menu plugin ships a gateway — the free one has no gateway code at
all, and Pro's only gateway-aware file is `PaymentMethodsApi`, which lists what
the store enabled and flags what the app can finish.

**PayPal Standard is the fourth class core ships and it was not in the list.**
`WC_Gateway_Paypal::should_load()` registers it only on a store that already had
it enabled or that has PayPal orders, writing the answer to its own
`_should_load` option. A new store therefore has no redirect gateway at all, and
no way to get one from core — which is easy to miss, because the class file is
right there in `includes/gateways/paypal/`.

Then the ruling, 2026-11-17: the website developer will use **WooCommerce's
built-in gateways only**. Task 12.3 (native card, `flutter_stripe`) is deleted
rather than deferred, Apple Pay and Google Pay go with it, `payment_data` stays
unused in v1 — every remaining gateway has `has_fields` false and collects
nothing at checkout — and 12.2 shrinks from "PayPal and every regional
processor" to one legacy gateway the store may never switch on.

**Two reasons were doing the work of one.** Card was deferred in v1 planning
because it looked expensive, and it is now gone because it is unwanted. Only the
second settles anything, and the first had been standing in for it since the
plan was written — a cost estimate reads like a decision for as long as nobody
asks the store.

## Three routes needed the token the interceptor was stripping
`AuthInterceptor` excluded **every** path under `/fmp/v1/app/auth/` from the
`Authorization` header. That was right when it was written: the four routes
there — login, register, refresh, logout — take no customer. Task 3.10 then
added four more under the same prefix, and three of them *require* one.

So `change-password`, `change-email` and, as written, `delete-account`
answered a signed-in customer with **"You must be signed in to do that."**
Change password and change email had been broken that way since task 3.11
shipped, and nothing noticed for a month.

**Nothing could notice.** Every test above this layer stubs `AuthRepository`,
so no interceptor runs in any of them; the interceptor's own test listed the
four routes it excluded and asserted they carried no header, which is exactly
the behaviour that was wrong for the newer three. A test that enumerates the
cases a rule was written for cannot fail when a case is added — and a *prefix*
is an invitation to add one. The rule is now the list of routes that take no
customer, named one by one, with a test that walks the other three and
demands the header.

It took running the app on a phone to see any of it. Found while verifying
task 14.1 on the OnePlus against the dev site, within two minutes of the first
screen.

## A screen test and a device test answer different questions
Task 14.1 had ten green tests, a clean analyze, and a plugin probe with twenty
passing assertions, and the feature did not work at all on a phone. The three
layers were each right about their own layer: the widget tests proved the
screen calls the repository and signs out, the probe proved the route deletes
the right things, and neither of them is the wire between the two.

Worth stating plainly, because the suite is 996 tests and it is tempting to
read that as coverage of the app: **everything from `ApiClient` down is stubbed
in every screen test in this project.** Interceptors, headers, URL
construction and status-code mapping are only exercised by
`test/core/network/`, and only against a fake adapter. Anything that lives in
that gap is found on a device or not at all. See the device recipe in this
file; the run is cheap and it has now paid for itself twice.

## Three for three: the hook axis finds what a feature audit cannot
Task 14.2 makes the third rule the website enforces on a path the app does not
travel — 8.3 for purchasability, 8.9 for slot validation, and now the Kitchen
Monitor's pause, which is one `add_action` on `woocommerce_checkout_process`
and no setting of its own on the screen that matters.

All three were found the same way and none by walking the vendor's feature
list. **The axis is `add_action`/`add_filter` on a WooCommerce checkout hook,
diffed against what the Store API actually fires.** Run it once more before
release rather than a fourth time after it.

The shape of the fix is now settled too, and worth copying rather than
re-deciding: the same
`woocommerce_store_api_checkout_update_order_from_request` hook, which is
handed the request and runs before payment; gated on `X-FMP-App`, because the
website's own block checkout goes through that route and has the same hole,
and closing it for everyone would change which orders live stores accept on a
plugin update; and judged against **what the order asks for** rather than the
clock, since the request time and the slot are not the same question.

## A pause has two answers, and they are both right
`order-types` reports whether the kitchen is taking orders **now**;
`AppPauseGuard` judges the **chosen slot** when the order is placed. They can
disagree, and that is the design rather than a race to paper over: a scheduled
pause can cover a time the payload knew nothing about, and can equally have
lifted by the time the customer is served.

The rule that keeps it honest is which one is load-bearing. The payload exists
so a customer is not asked to fill in a checkout they cannot submit; the guard
is what the store relies on. Anything that treats the read-side answer as the
rule — caching it, trusting it at submit, blocking the button on it alone —
puts a judgement about one moment in charge of an order about another.

## A required field below the fold looks exactly like a dead button
The pause message would not appear on the device, through two attempts and
three screenshots. The tap was landing and the ripple was drawing; nothing
happened because the dev store has a **required checkout field** from task 8.2
(`Apartment / buzzer *`) sitting below the fold, and `_placeOrder` validates
the form before it reads `checkoutReadinessProvider`.

That order is correct — a message beside the field beats the same complaint in
a snackbar — and the screen does scroll a failed field into view. But from the
bottom of a long checkout, with the button under your thumb, "validation
failed somewhere up there" and "the button is broken" look identical. Worth
remembering the next time a device run produces nothing at all: **scroll
before concluding.**

## The app's own brand red does not meet AA for body text
`#fc202e` against white is **3.9:1**. WCAG AA asks 4.5:1 for normal text and
3:1 for large text and UI components.

Found by writing task 14.3's contrast floor at the obvious 4.5 and watching the
first test fail — on the app's own colour, not a store's. A 4.5 bar there would
have darkened the design's red on every screen, inside a task whose whole point
was honouring somebody else's.

The brand is used as a **background** for button labels, header text and
badges, which is the large-text and UI-component case, so 3.0 is the bar that
matches how it is drawn, and it leaves the design untouched. That is a defence
of the threshold, not of the colour: anything that puts small body text on the
brand is below AA today. **Task 14.9 should decide whether the red itself
moves**, now that the number is measured rather than assumed.

## A launch payload must not answer a question that goes stale
`GET /app/config` was specified to carry the ordering-paused state, and it does
not. It is read once, at launch; a kitchen that pauses twenty minutes later
would still be "open" in it for the whole session.

The rule that came out of it is worth keeping: **what belongs in a launch
payload is what cannot change while the app is open** — the store's name, its
logo, its colour, whether it is a shop at all. Anything that has to be true at
the moment it is used belongs on the request that uses it. The pause rides on
`/order-types`, which the checkout re-reads; the config route carries identity.

The same test applies to the next field anyone is tempted to add there: if a
screen would be wrong for acting on a twenty-minute-old copy of it, it is not
configuration.

## Honouring a brand colour is a foreground decision, not a background one
The app draws white on the brand everywhere — the design says so and some
twenty-five widgets say so in their own comments. So "use the store's colour"
has two answers when the store's colour is pale, and they are not equivalent:

- derive an `onBrand` and thread it through every one of those call sites,
  which is faithful to the hue and leaves a store that picked pale yellow with
  an app that looks nothing like the design — dark text here, light there,
  decided per widget;
- keep white and darken the colour until white works, which keeps one rule for
  the whole app and tells the store, honestly, that the hue is theirs and the
  legibility is ours.

Task 14.3 took the second. Worth recording because the first is the instinct,
and it is the more expensive and less predictable of the two. The decision
belongs to whichever of foreground and background the design has already
committed to — here, white.

## WordPress ships a privacy policy page, as a draft, forever
Every install has one: page 3 on the dev store, titled Privacy Policy, with
`wp_page_for_privacy_policy` pointing at it — and status `draft`. Almost
nobody publishes it.

`get_privacy_policy_url()` returns an empty string for a draft, which is why
task 14.4 reads that rather than the option. Reading the option and building a
permalink would have produced a link to a page that 404s for logged-out
visitors, shown on the account screen, which is the first place a store
reviewer looks.

**The consequence is a release dependency, not a code detail.** Both consoles
require a reachable policy URL for an app that creates accounts. A store that
never published the page has none, the app correctly shows no row, and the
submission fails. `curl .../app/config` and look at `privacy_policy_url`
before any upload.

## An Android `<queries>` block decides whether a feature exists
`url_launcher`'s `canLaunchUrl` answers **false** on API 30+ for a scheme the
manifest has not declared in `<queries>`, because package visibility hides
which activities handle the intent. A row gated on it simply disappears.

The failure mode is the nasty one: it works on older devices and in most
emulators, and vanishes on current phones — the opposite of the usual "new API
breaks, old works" shape, and invisible to a widget test, which has no package
manager at all. Anything that opens an external app from here needs its intent
declared alongside the code that launches it.

## The signed-out screen is a screen a reviewer will see
Task 14.4's rows went on the account screen, which was correct and still
wrong: that screen renders a signed-out state for anyone not logged in, and a
store reviewer opens the app without making an account. The policy was
unreachable for exactly the person it is there to satisfy.

Worth generalising, because the app has several of these: **the signed-out
state of a screen is not an empty version of it.** It is what a reviewer, and
a first-time customer deciding whether to hand over their details, actually
see. Anything required to be reachable has to be reachable there.

## A modal sheet from a tab's navigator opens under the shell's cart bar
Task 14.5's filter sheet came up on the device with its **Show dishes button
entirely hidden** behind the floating cart bar. The shell paints that bar in a
`Stack` above its own navigator, so anything shown by an inner navigator is
below it.

`BranchPickerSheet` hit this in Phase 5 and fixed it with
`useRootNavigator: true`, and the comment it left is why this one took two
minutes instead of an afternoon. **Every modal from a screen inside the shell
needs it** — the symptom varies with how tall the sheet is and whether the
cart has anything in it, which is what makes it easy to miss.

Widget tests cannot see any of this: they pump the screen without the shell,
so the bar that collides is not in the tree. This is the third device-only
find in Phase 14, after the auth interceptor and the signed-out policy row.

## A fake that is wrong in the same direction as the code proves nothing
The Store API **ORs** `tag=22,24`: two tags widen the list. A fake repository
that ANDed them would have made every filter test pass while describing the
opposite of the real behaviour, and the first customer to tick two tags would
have found it.

The rule that came out of it: **a fake's semantics are part of the contract it
fakes**, not an implementation detail of the test. Where the real thing has a
behaviour worth asserting — OR not AND, a 400 rather than a default, a page
that shrinks as it is erased — the fake copies it or the test is theatre.
Checked against the live server first, then taught to the fake.

## An empty parameter is not the same as an absent one
`orderby=` is a **400** from the Store API; omitting `orderby` leaves the
store's own arrangement. So "no sort" cannot be modelled as an empty string,
and `MenuSort.storeOrder` carries a null `orderby` that the query builder
drops entirely.

Worth stating because the instinct is to give an enum a default string value
and send it always. The same shape turns up on `tag`, where an empty list must
not become `tag=`. Anything built from a query map needs to know which of its
parameters are *omitted* rather than *empty*.

## A price label and a real price are both true, and both have to show
Price Label replaces the price on every listing surface, and `Add to cart`
still says `$4.50`. That looks like a contradiction on the dish screen and is
not one: the label is how the store describes its pricing, and the button is
what this customer will be charged for what is in front of them.

Hiding the real number would be the actual bug. A store using Price Label has
still set a numeric `_regular_price` — WooCommerce needs one for the cart,
sorting and tax, and the free plugin's own notes say so — so the money is real
whatever the words say. **The rule: a label may replace a price wherever the
customer is browsing, and never where they are committing.**

Worth saying out loud because the natural next request is "hide the price on
the button too", and that would mean a customer agreeing to a number the app
never showed them.

## A feature can ship bound to the post type nobody uses
Free 6.0.9's Price Label registered its metabox for `food-menu` and guarded
its getter on the same type. In `online_ordering` mode — the only mode this
app supports — a store's menu is WooCommerce **products**, so the feature was
invisible to every store that takes orders, and nobody noticed because it
works perfectly on a display-only site.

The tell was in the vendor's own spec: it asked the app to read
`_tlp_fm_price_label` *on products*, which the plugin could not write there.
**When a spec asks for a field on a type the feature was never registered
for, the gap is in the plugin, not in the reading.**

Worth checking the same way for anything else bound to `TLPFoodMenu()->post_type`
— `PostMeta::save()` has the identical early return, which `AppProductStoreApi`
already documents for `_ingredient_status`.


## A capability list cannot be published by the plugin that lacks the capability

The obvious design for task 14.7 was a `capabilities` array on task 14.3's
`GET /app/config`: the store says what it supports, the app reads it. It is
also useless for **exactly the stores this task exists for**. A Pro old enough
to be missing `app/wishlist` is old enough to be missing the code that would
have listed `app/wishlist` — so the stores that need the answer are the ones
that cannot give it, and a store too old for `/app/config` itself answers 404
to the question "what do you have".

What works is a route WordPress has registered since REST shipped:
`GET /wp-json/fmp/v1`, the **namespace index**, which lists every route in the
namespace whatever version registered them. One request at launch, no plugin
support needed, and it is accurate about builds that predate the app entirely.
Roughly 18 KB on the dev store; only the keys are read.

The index publishes a route as `/fmp/v1/app/orders/(?P<id>\d+)/tracking`. That
is normalised **per segment** — a segment containing `(?P<` is a parameter —
rather than with one regex over the whole key, because the patterns themselves
contain brackets, braces and nested groups that a single expression gets wrong.
A request path is normalised the same way from the other end: every parameter
in this namespace is numeric, so a digits-only segment is a parameter and
nothing else is, and the app never has to parse a regex it was handed.

## WordPress answers 404 for two unrelated things, and the app wanted only one

`CapabilityInterceptor` keys on `code: rest_no_route`, not on the status. Both
cases were checked against the dev store:

```
GET /fmp/v1/app/wishlist      404  {"code":"rest_no_route"}
GET /fmp/v1/app/products/999/addons  404  {"code":"fmp_app_product_not_found"}
```

The first means nothing is registered at that path: the store does not have the
feature and will not until it is updated. The second means the route is there
and the *thing* is not — a deleted dish, somebody else's order. Keying on the
404 alone would **disable add-ons for the rest of the session because one dish
had been removed**; keying on nothing would go on showing "That is no longer
available." for a feature the store never shipped.

The interceptor also checks the request was inside the plugin's own base, so a
404 from the Store API or from WordPress core is none of its business, and it
trims by the base's **path length** — which is what makes a site in a
subdirectory (`/demos/food-menu/wp-json/fmp/v1`) read the same as one at the
root.

## The store this task is for was measurable this morning and is already gone

Read off `radiustheme.net/demos/food-menu` earlier on 2026-11-17 and kept
verbatim as the `releasedPro` fixture: **five** `app/*` routes — `auth/login`,
`register`, `refresh`, `logout` and `app/me` — out of the twenty-seven the app
calls. Opening Orders against that store produced an error for a feature it
never had, which is the whole of what this task is about.

**By the time 14.7 was finished the same site served all twenty-seven.** The
demo has been updated to a build carrying the app work — `/app/config` answers
there now, with 14.3's colour and 14.4's policy URLs — so it is no longer an
example of an older store, and the standing constraint that the iPhone cannot
exercise anything newer than the released plugin has lifted with it.

The fixture stays regardless, because **a store with five routes** is the case
worth testing whether or not any URL currently serves it. That is also why both
fixtures are *captured rather than written*: a hand-written route list would
agree with `PluginRoute` by construction and prove nothing, so these were pasted
from two real stores, regex groups and all. One test asserts the dev store has
every route the enum names, so a typo in a template fails the suite instead of
quietly hiding a feature from every store.
## A probe that cannot be made must not be read as a store with nothing

`StoreCapabilities` has three states and the third is the one that matters.
`fromIndex` is authoritative both ways, and `absent` — a `rest_no_route` on the
index itself — means there is no Food Menu plugin here, which is the one time
switching everything off is the honest answer.

Anything else is `unknown`, and **`unknown` assumes every feature is present**.
A dropped connection at launch is not a store without a wishlist, and the
alternative strips the app to a bare menu for a customer on a bad tunnel. It is
the same ruling `StoreConfig.unknown` already makes about ordering. The
per-request fallback then learns the truth from refusals, so the cost of
guessing generously is one failed request per absent feature, once.

`capabilitiesProvider` resolves to `unknown` **while the probe is still in
flight** for the same reason read the other way round: assuming absent until it
lands would make the wishlist heart, the branch picker and the account rows pop
into existence on every launch of every store, to spare an older store a
flicker. Hiding late is rarer and cheaper than appearing late.

A refusal is held on the controller rather than only in the state, so a
re-probe cannot un-learn it: the index says what *exists*, but a route that
answered `rest_no_route` is a fact about the store in front of the app.

## No cached menu, and that is a decision rather than an omission

Doc A3.11 pairs pull-to-refresh with "a cached last menu", and task 14.8
shipped the first without the second. Ruled 2026-11-17.

The app carries **no persistence package at all** — no `shared_preferences`,
no `hive`, no `sqflite` — so caching the menu is not a code change but a new
dependency plus staleness rules, invalidation on branch switch and on store
config change, and a second source of truth for what a dish costs. On an app
whose whole purpose is taking orders, a cached price is not a stale pixel: it
is a customer told one number and charged another.

Pull-to-refresh is the half that carries the user-visible benefit, and it
carries none of that risk. The same reasoning task 11.1 used to decline
`connectivity_plus`: per-screen truth beats a stored claim. Worth revisiting
if a store asks for offline browsing, not worth adding unasked this close to
release — and if it is ever added, the rule is that the cache may paint the
screen but must never price an order.

## A refreshing provider is loading *and* still holds its last value

Both screens this task touched matched `AsyncLoading()` before the value:

```dart
AsyncLoading() => const Center(child: CircularProgressIndicator()),
AsyncError(:final error) => _Failure(error: error),
AsyncData(:final value) => theList(value),
```

That reads correctly and is wrong under a pull. Invalidating a provider puts
it back into `AsyncLoading`, but Riverpod carries the previous value along, so
the first arm matches and **the screen a customer just pulled on is replaced
by a full-screen spinner** — the list vanishing out from under the thumb that
asked for it to be reloaded. Adding the `RefreshIndicator` alone would have
shipped exactly that.

Matching the value first fixes it:

```dart
AsyncError(:final error) => failure(error),   // nothing to keep showing
AsyncValue(:final value?) => theList(value),  // refreshing, but has data
_ => const Center(child: CircularProgressIndicator()),  // first load only
```

Order matters between the two screens and differs on purpose. The menu puts
**error before value**, because a menu that could not be reloaded should say
so and `_Failure` carries task 11.1's retry. The order detail puts **value
before error**, because an order already on screen is still correct and worth
more than an error page; a failed refresh there is reported with a snack bar
instead. An indicator that retracts in silence reads as "nothing has changed"
rather than "that did not work".

## A provider family keyed on the wrong id refreshes nothing, silently

`_refresh` was first written against `order.id` — the id on the order the
screen had already loaded. The screen watches `orderProvider(orderId)`, keyed
on the id it was **routed to**. On the dev store those differ: the fixture
order's own id is 62 while the screen was opened on 64.

The failure is quiet in the worst way. The indicator turns, a request really
does go out, it succeeds, and the screen never changes — because what was
invalidated is a provider nobody is watching. No error, no log, nothing to
notice except that pulling does not work.

A test caught it on the first run (`expect(repo.requested, [64, 64])` saw
`[64, 62]`), which is the argument for asserting *what the fake was asked
for* rather than only what the screen ended up showing. A screen that never
changes passes any assertion written about its contents.

## `RefreshIndicator` needs a scrollable child, and empty states are not one

The menu list's empty, dead-end-search and failed states were each a centred
box. A `RefreshIndicator` wrapped round them does nothing at all: there is no
scrollable to overscroll, so the gesture is never recognised — and those are
the three screens a customer is **most** likely to pull on, since an empty or
broken list is exactly when somebody tries again.

`_scrollable` wraps them in a `SingleChildScrollView` with
`AlwaysScrollableScrollPhysics` and a `ConstrainedBox` holding it to at least
the viewport height, so the box still centres and the pull still works. The
dish list needs the same physics for the same reason: a menu of three dishes
does not overscroll on its own.

## The two backends have different customers, and the docs mean the one they name

Half an hour went into a login that was never going to work:
`claude.devicetest@foodmenu.test` is the **demo site's** test customer, and
task 14.8 was being verified against the **local dev store**, where that
account does not exist. It authenticates against
`radiustheme.net/demos/food-menu` exactly as `LOCAL_DEV.md` says. The local
store's customer is `customer@foodmenu.test` / `Customer@2020##`, the
credential in the same file's curl example, and it owns six active orders —
which is what the order-detail pull was actually checked on.

The table naming the device-test account sits under **"Live site — the iOS
testing target"**. Read the heading before copying the row.

Two mechanical traps found on the way, both worth keeping:

* **`adb shell input text` drops a `#`.** Send `KEYCODE_POUND` (18) as a
  separate `input keyevent` instead. A password that is silently one
  character short looks exactly like a wrong password.
* **The Latin keyboard capitalises the first letter of an email field.**
  WordPress forgives it — `get_user_by('email')` compares under a
  case-insensitive collation — so it is a red herring rather than a cause,
  and chasing it wastes a login attempt against a rate limit that is real
  and keyed on your IP.

## The only thing in the app that broke at large text was the add-to-cart button

Task 14.9 drew every screen at 1.0, 1.5 and 2.0 — Android's accessibility
slider reaches 2.0 and iOS goes past it — by walking the shipped router and
collecting overflow errors. The sweep found **one** overflow in the whole app,
and it was on the control the app exists to offer.

The dish screen's add bar puts the label and the running total in one `Row`
inside the button. At the system size they fit with room to spare; at **1.5**
they were half a pixel over, and at 2.0 fifty-eight. That matters more than it
sounds: in a debug build an overflow is a striped bar, but in **release it is
just the end of a word quietly cut off**, so which the customer gets depends
only on the build they installed.

The label is now `Flexible` and ellipsizes; the price is not and does not.
Task 14.6 made the same ruling for the Price Label — a store may choose the
words, never whether the figure the customer is about to be charged is
legible.

**That the rest survived 2.0 is the useful half of the result.** The layouts
are mostly sized from text already, and the one that was not had been written
as a plain `Row` of two `Text`s.

### Two traps in writing that sweep

The journey harness pumps at a **2400dp-tall viewport** so cards below the
fold are built and tappable. That is right for a journey and useless for this:
nothing overflows vertically on a screen that tall, so the first version of
the sweep passed by construction. It pumps at 390×844 now.

`tester.pageBack()` insists on a `CupertinoNavigationBarBackButton`. This app
draws its own back controls, so the sweep pops the navigator directly.

## A screen reader was told "button" six times over

The same sweep, asked a different question: walk the semantics tree for nodes
that take a tap and carry no name. That is the question TalkBack and VoiceOver
actually ask, and unlike a grep for `Semantics(` it can only find what is
really there rather than what somebody already thought about.

Six controls had no name: the quick-add `+` on **every dish card**, both
stepper buttons on the dish screen, and **three separate back buttons** —
`ScreenHeader`'s, the dish screen's floating circle and the order detail's own.
The back buttons are the point: the app draws its own rather than using an
`AppBar`, so none of them inherited the name a `BackButton` would have carried,
and the only way off half the screens announced as an unnamed tappable.

`QuickAddButton`'s label says **what the tap will do**, which that widget is
the one place that knows: a dish needing choices opens the dish screen instead
of adding, and promising "add" there would be a lie told only to the customer
who cannot see that a screen opened instead.

**A tooltip counts as a name.** The address card's `⋮` has an empty label and
`tooltip: 'Address options'`, which screen readers announce — the first run of
the audit reported it as a fault, and it is not one. The check reads both.

## Every tap target in the app is under the minimum, and that is a design question

Measured across every screen, all of them below Material's 48dp and Apple's
44pt:

| Control | Size |
|---|---|
| Wishlist heart on a dish card | 30×30 |
| Quick-add `+` on a dish card | 34×34 |
| Dish back, stepper `−`/`+`, dish-screen heart | 38×38 |
| Address options `⋮` | 40×40 |
| `ScreenHeader` and order-detail back | 42×42 |
| Order tabs, category chips, add-on option rows | 38–40 tall |

**Not fixed, and deliberately.** These sizes come from the design rather than
from an oversight, so changing them is a design decision rather than a bug
fix: raising the squares to 48 makes dish cards taller and the `+` noticeably
heavier against the card art, and expanding only the *touch* area trades a
small-target problem for a wrong-target one where the heart and the `+` sit
close together. Ruled 2026-11-17 to record the measurements and leave the
sizes to whoever owns the design.

The two fixes that needed no such decision — the overflow and the labels —
shipped in the same task.

## `needs_payment` is false for every order that is waiting for money
WooCommerce counts an order as needing payment only while it is **pending or
failed** — `WC_Order::needs_payment()` checks
`woocommerce_valid_order_statuses_for_payment`, which is `[ pending, failed ]`
— and both offline gateways move the order to **on-hold** in
`process_payment()`. So the field reads **false** for exactly the orders whose
customer still has to go and make a transfer.

`/app/orders/{id}` has carried `needs_payment` since 6.4 and it is the obvious
thing to branch on. Task 12.1 answers **paid-or-closed** instead:
`$order->is_paid() || $order->has_status( [ 'cancelled', 'refunded', 'failed' ] )`,
which says what is actually meant — once the money is in, or the order is off,
stop telling the customer how to send it. A test pins the trap so the next
reading of that field starts from the answer.

## The offline gateways' instructions are presentation, not data
`WC_Gateway_BACS` and `WC_Gateway_Cheque` both publish their `instructions`
through `woocommerce_thankyou_{$id}` and `woocommerce_email_before_order_table`
— an `echo` of HTML on two paths a Store API order never takes. The same shape
as 8.9's slot rules and 14.2's pause.

Two near-misses worth recording, because both look like the shortcut:

- **`payment_result.payment_details` is empty for these gateways.** The Store
  API carries a generic key/value bag from `process_payment()`, and BACS and
  cheque return only `result` and `redirect`, so the obvious channel carries
  nothing.
- **`wc/store/v1/order/{id}` does not help either.** It has `needs_payment` and
  `payment_requirements` and no payment title, let alone instructions.

So the instructions are published as a field of their own. The bank rows reuse
core's **option and filters** rather than its markup —
`woocommerce_bacs_accounts` and `woocommerce_bacs_account_fields`, both passed
the order id — so a store that customised them for its website gets the same
answer in the app. `WC_Gateway_BACS::get_country_locale()`, which decides
whether a sort code is called "Routing number" or "BSB", is **private**, so
that map is mirrored with a comment rather than called.

## Enabling Stripe enables nine gateways, and the app shows four
Switching on the Stripe plugin's card gateway turned on **nine** payment
methods at once — card, Amazon Pay, BLIK, Klarna, Affirm, EPS, Bancontact,
Link and Cash App Pay — each a gateway id of its own in
`wc/v3/payment_gateways`.

The app showed **four**. `/app/payment-methods` lists what the store has
*enabled*, and `PaymentMethods.offered()` then intersects it with
`cart.payment_methods`, which is WooCommerce's own answer for *this* cart. The
EU-only methods are not available to a US/USD cart, so they never reached the
screen. Task 6.3's two-source rule doing its job: the store says what it
accepts, the cart says what it can accept here, and neither is trusted alone.

Worth knowing before a demo: a store that wants one tidy card option has to
turn the other eight off in WooCommerce. Nothing in the app can do it.

## The app's preselected gateway follows the store's own sort order
`PaymentMethodsApi::default_id()` returns the first **supported** gateway in
the order WooCommerce sorted them. Adding `bacs` and `cheque` to the supported
list in 12.1 therefore changed what the app preselects — bank transfer, which
sorts above cash on delivery on the demo store, instead of cash.

That is the rule behaving as written rather than a regression, and the fix is
a store setting: reorder the gateways in WooCommerce → Settings → Payments.
Recorded because the first reading of it on a device looks like the app
choosing for itself.

## A store in "coming soon" mode cannot take a redirect payment
WooCommerce's site-visibility setting puts the whole front end behind "coming
soon" for anybody not logged in. The **REST API is not gated**, which is why
the app works perfectly against such a store — and why this stayed invisible
until task 12.2 opened a browser.

A redirect gateway hands back a URL on the *website* — Razorpay returns
`$order->get_checkout_payment_url()`, the order-pay page — and the customer
opens it in a plain browser with no admin session. On the demo store that
page answers **"Food Menu is coming soon"**, so the payment cannot be made.
Nothing about this is app-specific: a web customer would hit exactly the same
wall.

Worth checking before any redirect-gateway test, and before launch: the store
must be **Live**, not coming-soon, for PayPal, Razorpay or any other gateway
that finishes on the website. Curl the site root **without** the admin cookie
— as admin it looks fine.

## `inAppBrowserView` cannot tell you where it ended, and that is fine
`LaunchMode.inAppBrowserView` is a Chrome Custom Tab on Android and an
`SFSafariViewController` on iOS. Both are the right surface for a payment —
they keep the customer in the app, share the system cookie jar, and are what
the gateways ask for, PayPal actively refusing to sign anybody in inside an
embedded webview — and **neither reports the URL it closed on**.

So there is no return URL to intercept, which rules out the pattern most
redirect-payment code is written around. Task 12.2 uses **resume plus a
re-read of the order** instead, and that turned out to be the stronger design:
one path covers the customer who paid, the one who cancelled, the one who
killed the browser, and the one who paid on a desktop and came back later.
Nothing is ever inferred from a URL the app guessed the shape of.

The cost is that the app cannot know *instantly* that payment succeeded — it
knows when the customer returns, or when they tap "I have already paid".

## `needs_payment` is right for a redirect gateway and wrong for an offline one
Two tasks, same field, opposite answers, so this is worth stating plainly:

| Gateway kind | Status after checkout | `needs_payment` | Used? |
|---|---|---|---|
| Bank transfer, cheque | `on-hold` | **false** | No — task 12.1 answers paid-or-closed instead |
| Razorpay, PayPal | `pending` | **true** | Yes — task 12.2 branches on it |

WooCommerce counts only pending and failed as needing payment. A redirect
gateway leaves the order pending until the money arrives, so the field means
exactly what it says; an offline gateway parks it on hold, where the same
field goes quiet. Anyone unifying the two will break one of them.

## Retrying a payment does not create a second order
The obvious fear with a payment screen that can be retried is a pile of
abandoned orders, one per attempt. It does not happen: placing again on an
**unchanged cart** updates the existing pending order rather than creating a
new one. Measured on the demo store — order #66 created at 06:28, modified at
06:47 by a second Place order, and no #67 anywhere.

That is WooCommerce's Store API reusing the draft order it keeps against the
cart session. It means the app's **Pay now** is safe to press repeatedly, and
it is also why the order number a customer sees does not change when they give
up and try again an hour later.

Worth knowing the boundary: this holds while the cart is the same. Change the
cart and the next checkout is a different order.

## A webview silently does nothing with a `upi://` link
Not an error, not a blank page — nothing at all, which on a payment screen is
indistinguishable from a dead button. Every UPI app and most banking apps are
reached through `upi://` or `intent://`, so a redirect gateway in India walks
into this immediately.

`classifyPaymentUrl()` answers `delegate` for any scheme that is not http,
https or about, and those go to the system with
`LaunchMode.externalApplication` — the one case where leaving the app is the
right answer, because the app being asked for is a banking app.

The same function matches the **return** on `order-received` in the path and
never on the host. The store's domain differs per deployment and a gateway can
host the return page itself, so a hostname check is the kind of thing that
passes in testing and fails on somebody's production site.

## PayPal's login does work in a webview, and its cancel link does not come back
Two corrections from putting PayPal on a device, both the opposite of what was
assumed when task 12.2 chose a Custom Tab.

**PayPal signs people in inside a webview.** The sandbox login page rendered
and accepted input in `webview_flutter` on Android. The claim that it refuses
embedded webviews — written into 12.2's reasoning and its commit message — is
withdrawn. The case for a Custom Tab rested on not adding a dependency, which
is a weaker argument and lost to 12.4 anyway. Worth re-checking on iOS and in
live mode before anyone relies on it.

**Its cancel link strands the customer.** "Cancel and return to Food Menu"
does not come back to `order-received`, and carries no `cancel_order` — it
lands on the shop's **cart page**. 12.4's first build matched only those two
patterns, so the webview rendered the shop's own website inside the app, with
no way forward and the app's header still saying "PayPal". Found on the first
device run, which is the whole argument for doing one.

The rule now is **host-based**: back on the store's own host, on anything that
is not the `order-pay` page the payment started from, means the payment is
over — paid, cancelled or abandoned — and the order decides which. Gateways
return wherever the store told them to, so enumerating their landing pages was
never going to hold.

## The app's customer is a guest to the website, and four things check for that
The app signs a customer in with a bearer token. The **website** wants a
WordPress cookie. Anything the app hands a customer to on the store — a pay
page, a receipt, an account page — therefore meets them as a **guest**, and
WooCommerce has four separate guards that notice:

| Guard | What the customer saw |
|---|---|
| Checkout **block** loads the order from `wc/store/v1/order/{id}` | 401 `woocommerce_rest_invalid_billing_email`; the block drew nothing |
| `order_pay()` needs `pay_for_order` in the URL | the receipt view: a summary with nothing to pay with |
| Guest email verification, outside a 10-minute grace period | "verify the email address associated with the order" |
| `current_user_can( 'pay_for_order' )` | "Please log in to your account below to continue to the payment form" |

Each one hides the next, so fixing one reveals another and every fix looks
like it did not work. Task 12.3 went through all four in order.

**The pattern to carry forward**: any future hand-off to a website surface —
an invoice, a subscription page, a reservation — meets the same wall, and the
answer each time is the **order key**, which is WooCommerce's own credential
for guests and for the links it emails.

## Two theories that were wrong, and what settled them
Worth recording because both were plausible and both cost real time.

**"An empty cart kills gateway availability."** The Store API empties the cart
when the order is created, and gateways' `is_available()` consults the cart,
so a pay page with no gateways looked explained. It is not true: logging on
the pay page showed `stripe enabled=yes is_available=true` and four available
gateways, with the cart empty. A filter written against that theory was
reverted.

**"The webview is at fault."** The card form never appeared in the app, and a
webview is the obvious suspect. Opening the same URL in Chrome on the same
phone showed exactly the same blank page, which ended that line of enquiry in
one step.

The lesson is the same for both: **reproduce locally and instrument it.** Ten
minutes with a logging mu-plugin on the dev site answered what an hour of
inference from curl against production had not, and would have caught the
first theory before any code was written for it.

## A form taller than the screen can refuse in silence
`FormState.validate()` marks every failing field and returns false. Where the
field is drawn is not its problem — and when the button that triggered it is
pinned to the bottom of a scrolling page, a failure above the fold produces no
visible change at all. On a device that is indistinguishable from a broken
button, and it was read as one for several minutes during task 12.5's device
pass before the page was scrolled up.

It only bites once a **store** adds fields. The app's own inputs sit near the
top of the checkout, so during development everything it validates really is
on screen, and the assumption gets written down as a comment and believed.

**`FormState` does not expose its fields**, so there is no `firstInvalid` to
scroll to. Walking the element tree under the form for the first
`FormFieldState` with `hasError` is the way; inside a `ListView` tree order is
visual order, so the first hit is the topmost failure.

**A field that has scrolled away may not be mounted.** `ListView(children:)`
builds elements lazily, and a recycled field has no `BuildContext` to scroll
to — `find...first` on it throws `Bad state: No element` rather than coming
back empty, which is its own small trap in tests. Any "reveal the error"
routine needs a fallback for the case where the error exists but its widget
does not.

**The test harness hid it.** `CheckoutHarness.pump` uses a 390x**2400**
surface so that tests never have to scroll, which is the right default and
also means no existing test could have caught this. The regression test asks
for 390x700 explicitly.

## The pay page preselects a gateway, and it is not the one the customer chose
`WC_Shortcode_Checkout::order_pay()` re-renders the store's **whole** gateway
list and then calls `WC_Payment_Gateways::set_current_gateway()`. That method
has two branches: the session's `chosen_payment_method`, or — when there is
none — `current( $gateways )`, the **first available gateway**.

An app customer arrives in a fresh webview with no WooCommerce session, so the
fallback is the only branch that ever runs for us. Task 12.3 handed card orders
to this page and inherited the behaviour whole:

| | |
|---|---|
| The order summary, at the top of the page | `Payment method: Klarna` |
| The radio that is checked, below it | `cod` |
| The payment box that is **not** `display:none` | `cod`'s |

Three separate things on one page disagreeing, with the one that decides
furthest from the one the customer reads.

**It is not cosmetic.** `WC_Form_Handler::pay_action()` reads
`$_POST['payment_method']` and calls `$order->set_payment_method()` on it. A
customer who taps *Pay for order* without noticing the radio pays by a method
they did not pick, and the order's gateway changes underneath them to match.
On this store the first available gateway is **cash on delivery**, so the real
outcome is worse than a wrong card: the order converts to cash and nobody is
charged at all.

**`before_woocommerce_pay_form` is the hook.** It is the only one that fires
after `set_current_gateway()` and before `form-pay.php`, and it is handed the
gateway list. The array is a copy; the gateways inside it are the same objects
the template reads `chosen` from, so setting the property there lands.

**Clear every flag before setting one.** WooCommerce's gateway objects are
singletons for the request, so `chosen` is sticky — setting the right one
without clearing the rest leaves two radios checked, and the browser honours
the last.

**A gateway can go away between placing and paying.** `is_available()` is
re-evaluated on the pay page, and the store may have switched one off since.
Nothing is preselected in that case, deliberately: an unpaid order is
recoverable and an order silently paid by the wrong method is not. A notice
says which method went away, because a page with no radio checked and a button
answering *"Invalid payment method."* is the same silence as
[the form that refuses off-screen](#a-form-taller-than-the-screen-can-refuse-in-silence).

**The list is not narrowed to the single gateway.** A customer whose card is
refused needs another way to pay, and a page offering one method that does not
work is a dead end. Preselecting is enough — the mis-pick was silent, and a
deliberate change is not.

**Razorpay and PayPal were never affected.** They answer the checkout with a
redirect URL of their own (task 12.2) and never touch the pay page. Only the
gateways 12.3 defers here were ever at risk, which is why five tasks of
payment work went past this.

## Every WooCommerce gateway is covered, and the one shape that would not be
Asked plainly on 2026-11-22: can the app take **any** gateway WooCommerce
registers, including the "Accept payments with Woo" partners? Read off the
code rather than guessed, and then tested.

**Yes, because the pay-page route is a catch-all rather than a list.**
`AppWebCheckout::defer_to_pay_page()` returns early only for ids in
`PaymentMethodsApi::app_handled_ids()` and defers **everything else** to
`order-pay`. Nothing has to be added for a new gateway; the partners in
WooCommerce's own Payments directory are ordinary plugins registering ordinary
`WC_Payment_Gateway`s, and they land in one of the three routes automatically.

**The one shape that would defeat all three** is a gateway that *collects
fields* but is **blocks-only** — one that registers a JS payment method for
the Checkout block and inherits `WC_Payment_Gateway::payment_fields()`, whose
base implementation only echoes a description. `AppWebCheckout` renders the
**classic** pay form, so such a gateway would draw a radio, no inputs, and no
way to pay. This is why `supported` is still a field in the payload rather
than a dropped constant.

Surveyed on both stores, and **nothing hits it**. Every gateway with
`has_fields` true defines its own `payment_fields()`:

| Plugin | Gateways registered | Own `payment_fields()` |
|---|---|---|
| WooPayments 11.3.0 | 17 | all |
| Stripe 11.2.0 | 22 | all |
| PayPal (PPCP) 4.2.2 | 11 | `ppcp-gateway` only — the rest redirect and collect nothing |
| Razorpay 4.8.9 | 1 | base only; redirects |

A base-only `payment_fields()` is harmless for a **redirect** gateway: the
page shows a description and the real work happens on submit, in
`process_payment()`. It is only fatal when the gateway needs card input.

**WooPayments is proved, not predicted.** Live demo site, order **#84**,
$1.90, test card 4242, `pi_3UeSzzCDMV1c6spb0FdDxKkT`, paid. The order carries
`AppWebCheckout`'s own note, *"Payment handed to the store's pay page for the
mobile app."* The app then said *"the kitchen has your order and is getting
started"* — wording task 12.1 reserves for a genuinely **paid** order — so the
payment state was read correctly, not merely the redirect.

### Four limits worth stating
Not gaps in routing; limits of what "handles a gateway" means here.

1. **No native card entry, for anything.** `payment_data` is unused in v1 and
   every card gateway goes through the webview. The app *completes* card
   payments; it does not *render* them.
2. **No saved cards.** The app's customer is a guest to the website, so
   WooCommerce's stored payment methods never appear on the pay page. Every
   payment is entered fresh.
3. **Wallet buttons render but are unproven.** Stripe's Link button and
   WooPay both drew on the pay page in the app's webview and neither was
   tapped. These need domain-association files served from the store; treat
   them as untested.
4. **Duplicate gateways read as a defect.** The live demo now runs the
   WooPayments *and* Stripe stacks together, so the checkout lists Klarna,
   Affirm, Amazon Pay, EPS and Bancontact **twice** with identical labels,
   plus three separate card rows, across 27 methods. Nothing is wrong with
   any of them and a customer cannot tell them apart. **A store running two
   gateway plugins is a merchant configuration problem the app cannot fix** —
   the titles are the merchant's and the app is forbidden from composing its
   own (see *Paying* in `CONTEXT.md`).

## WooPayments cannot be tested on the LAN dev site, at all
Worth recording because an hour went into proving it is not worth trying.

`WC_Payments_Account::get_cached_account_data()` opens with
`if ( ! $this->payments_api_client->is_server_connected() ) { return []; }` —
the **Jetpack/WordPress.com** handshake. No account means
`check_base_availability()` fails at the Stripe capability-status check, so
the gateway is never `is_available()` and never reaches the app.

The dev site is on a LAN address WordPress.com cannot reach, so:

- **Seeding `wcpay_account_data` does nothing.** The cache is never read; the
  guard above returns before it.
- **Faking the Jetpack tokens as well would be worse than useless.**
  WooPayments renders its card field from its own JS keyed to a *real*
  account, so the result is a blank form — indistinguishable from the
  blocks-only failure above. A test whose failure mode mimics the defect it is
  looking for is not a cheap test, it is a misleading one.
- `WCPAY_DEV_MODE` only selects test-mode onboarding and waives the HTTPS
  requirement. It does not conjure an account.

**Use the live demo site**: public HTTPS is exactly what the handshake needs,
and it is where #84 was placed. The WordPress.com login is a human step that
cannot be automated from here.

## The iPhone was verified with a release build, and that is not a preference
The first iPhone pass against the live site, on 2026-11-23. Every check
passed — menu with real dollar prices, dish and add-ons, sign-in surviving a
force-quit, cart and checkout, and a card payment opening the store's pay
page — but only on a **release** build, and getting there cost four failed
launches that each reported something other than the real cause.

**A profile build launched from the home screen draws a white screen.** The
same binary, launched by `flutter run`, rendered the menu correctly off the
live site. Force-quit and tapped from the home screen it comes up blank. The
mechanism was **not established** and is recorded as an observation rather
than explained: profile is AOT-compiled and ought to run standalone. What
matters practically is that a white screen on an iPhone is not evidence of an
app defect, and the thing to reach for is a release build, which needs no
debugger, no VM service and no Xcode automation.

`CONTEXT.md` carries the recipe. The rest of this section is why each step is
in it.

## A locked iPhone fails the build with an error that never mentions locking
Three `flutter run` attempts died on:

```
No Xcode build settings have been found. Please check possible errors above.
Could not build the precompiled application for the device.
```

Nothing there is true. The build settings exist — running
`xcodebuild -showBuildSettings` **without** a destination prints them in full.
Adding `-destination id=<device>` is what fails, and only then does the real
error appear:

```
xcodebuild: error: Could not configure request to show build settings:
  Timed out waiting for all destinations ...
  error:The developer disk image could not be mounted on this device.
```

And one layer below that, in the CoreDevice log:

```
kAMDMobileImageMounterDeviceLocked: The device is locked.
```

**The developer disk image will not mount on a locked handset.** Developer
Mode was enabled, the pairing was good and the iOS 18.7.2 DDI was present and
valid the whole time — the phone was simply locked.

Two things worth keeping. `devicectl device info lockState` answers the
question directly, and **`unlockedSinceBoot: true` is not the field to read**;
`passcodeRequired: true` means locked *now*, which is what the mount cares
about. And a 5-minute auto-lock is not long enough for a cold build, so the
device re-locked mid-run twice; the DDI mount survives a later lock once it
has been mounted, but the first mount needs the screen unlocked.

Diagnosing this from the Flutter error alone is not possible. The chain is
four errors deep and the top one is actively misleading.

## A release build over a profile build is refused as a signing failure
Built release into a tree that already held a profile build, and the device
refused the install:

```
Unable to Install "Food Menu"
This app cannot be installed because its integrity could not be verified.
Failed to verify code signature of .../Frameworks/Flutter.framework
  : 0xe8008001
LegacyErrorString = ApplicationVerificationFailed
```

That reads as a certificate or provisioning problem and is neither. Both the
app and the framework were signed correctly — `Apple Development: Mamunur
Rashid`, team `M34L8S85ZF`, the same identity that had just installed a
profile build. The actual state was:

```
codesign --verify --deep --strict Runner.app
  Runner.app: a sealed resource is missing or invalid
```

**`flutter build ios` writes every configuration to the same
`build/ios/iphoneos/Runner.app`.** A release build over a profile bundle
replaces the payload and leaves a `_CodeSignature` that no longer seals it.
`flutter clean` then a release build produces a valid seal and installs.

This matters for task 13.2 beyond this one session: a release pipeline that
builds configurations in sequence without cleaning between them will hit
`ApplicationVerificationFailed` and send whoever reads it hunting through
certificates and provisioning profiles, which are not the problem. Verify the
seal before blaming the signature.

## `flutter run` on an iOS device is not scriptable the way `adb` is
The OnePlus is drivable end to end from a terminal. The iPhone is not, and the
limits are worth stating rather than rediscovered.

**`flutter run` needs Xcode's AppleScript automation, and needs Xcode closed.**
With Xcode running it got as far as installing and then failed after 131
seconds:

```
Error starting debug session in Xcode:
  Timed out waiting for CONFIGURATION_BUILD_DIR to update.
```

Flutter's own advice in that message — close Xcode and re-run — is the fix. A
background process cannot answer the automation permission prompt either.

**The VM service tunnel is the other half.** When it will not connect, Flutter
retries roughly every 1.6 seconds without limit; it reached **attempt #450**
on one run:

```
Exception attempting to connect to the VM Service:
  HttpException: Connection reset by peer, uri = http://127.0.0.1:52161/...
```

Those retries are not free. The app had rendered its menu and then stopped
responding to touch while they ran, and a second launch attached over the top
of the first made it worse. **A frozen iPhone app under `flutter run` is the
tooling before it is the app** — kill the run and relaunch standalone before
reading anything into it. `--host-vmservice-port` is the documented remedy and
did not help here, because the real blocker was the Xcode automation above.

**There is no process-list confirmation to lean on either.**
`devicectl device info processes` listed 527 processes and **never** showed
`com.foodmenu`, while `devicectl device process launch` reported the app
launched and held it open, and the customer could see it on screen. The
process list is not a reliable test of whether a Flutter app is running on
iOS; `devicectl device info apps` confirming installation plus a human looking
at the handset is.

With no CLI screenshot or input API, **the per-screen pass on the iPhone is
Habib's eyes**. What is automatable is build, sign, seal, install and launch,
and that is worth automating because each of those failed at least once here.
