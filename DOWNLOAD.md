# Assessment II — Submission downloads (Chrome UI recording)

## Final filenames
- `Ecommerce_Automation_Selenium_Java_TestNG.zip` — project package (zip root: `Ecommerce_Automation_Selenium_Java_TestNG/`)
- `Ecommerce_Automation_Chrome_Test_Execution.mp4` — **headed Chrome browser UI** suite recording (signup / login / search / cart / checkout)

This MP4 **supersedes** any earlier Maven-terminal / Extent-report-only recording.

## Direct browser downloads

### GoFile folder (both files)
**https://gofile.io/d/j8mvVf23**

Click each file’s download button in that folder.

### One-click pages (GitHub / jsDelivr)
| File | URL |
|------|-----|
| **MP4** | https://cdn.jsdelivr.net/gh/albyxactly/ecommerce-selenium-java-submission@main/download-mp4.html |
| **ZIP** | https://cdn.jsdelivr.net/gh/albyxactly/ecommerce-selenium-java-submission@main/download-zip.html |

Assets repo: https://github.com/albyxactly/ecommerce-selenium-java-submission

## Recorded run
- `mvn clean test -Denv=qa -Dbrowser=chrome -Dheadless=false -Ddemo.delay.ms=350`
- Xvfb `:99` 1920×1080 + headed Chrome
- **11 passed / 0 failed** (BUILD SUCCESS), ~3m 28s
- Video ~3m 41s

### Tests visible in the video
`completeEcommerceHappyFlow`, `loginWithInvalidCredentials` (×2), `signupWithDuplicateEmail`, `addModifyAndValidateCartQuantity`, `cartPersistenceAcrossNavigation`, `searchForExistingProduct` (×2), `searchWithNonExistingProduct`, `backNavigationDuringCheckout`, `checkoutWithoutRequiredPaymentInformation`

## Note on GitHub Release
A native `github.com/.../releases/download/v1.0.0-submission/...` Release could not be auto-created: the GitHub MCP token cannot create releases, upload binary release assets, or write Actions workflows (missing `workflow` scope). Published alternatives above provide direct browser downloads of the same binaries.
