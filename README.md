# Assessment II — Selenium Java Submission Assets

## Direct browser downloads

Open either link — the file downloads automatically in your browser:

| Artifact | One-click download page |
|----------|-------------------------|
| **MP4** (Chrome UI test recording) | https://cdn.jsdelivr.net/gh/albyxactly/ecommerce-selenium-java-submission@main/download-mp4.html |
| **ZIP** (Selenium Java TestNG project) | https://cdn.jsdelivr.net/gh/albyxactly/ecommerce-selenium-java-submission@main/download-zip.html |

Combined chooser: https://cdn.jsdelivr.net/gh/albyxactly/ecommerce-selenium-java-submission@main/download.html

### Final filenames

- `Ecommerce_Automation_Chrome_Test_Execution.mp4`
- `Ecommerce_Automation_Selenium_Java_TestNG.zip` (root folder: `Ecommerce_Automation_Selenium_Java_TestNG/`)

## Recorded run (Chrome UI)

- Command: `mvn clean test -Denv=qa -Dbrowser=chrome -Dheadless=false -Ddemo.delay.ms=350`
- Display: Xvfb `:99` 1920×1080
- Result: **11 passed / 0 failed / BUILD SUCCESS** (~3m 28s)
- Video length: ~3m 41s — shows Chrome browser UI (signup, login, search, cart, checkout), not Maven terminal

### Tests in the recording

1. `completeEcommerceHappyFlow`
2. `loginWithInvalidCredentials` (×2)
3. `signupWithDuplicateEmail`
4. `addModifyAndValidateCartQuantity`
5. `cartPersistenceAcrossNavigation`
6. `searchForExistingProduct` (×2)
7. `searchWithNonExistingProduct`
8. `backNavigationDuringCheckout`
9. `checkoutWithoutRequiredPaymentInformation`

Source framework: https://github.com/albyxactly/ecommerce-selenium-java
