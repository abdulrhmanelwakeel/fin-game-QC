# Fin-Game — Bug Report Summary

> **41 defects** logged during test execution. Full detail — description, stage, label, sprint and dates — is in the source spreadsheet under `bug-reports/`.

| Code | Title | Stage | Label | Status | Sprint |
|---|---|---|---|---|---|
| BUG-021534 | feature 2.1 missing info | Requirements validation | Missing Requirement | Backlog | — |
| BUG-023010 | At Complete Your Profile - Parent Phone field accepts phone numbers with invalid length without validation | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-023009 | At Complete Your Profile - Academic Year dropdown displays school levels when University is selected in Education/Work | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021715 | Videos Do Not Grant Points or Update Completion Status on iOS | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021713 | Incorrect Video Upload Behavior When Adding the First Lesson to a Course on iOS and Android | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021710 | Standalone Videos Do Not Grant Coins or Update Watch/Completion Status | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021709 | Icons Disappear After Tapping on iOS in Both Light and Dark Modes | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021708 | Profile Identity Data Is Cleared When Navigating Back from Contact Step in andriod and ios | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021707 | Date of Birth Year Picker Jumps Between Years While Scrolling in ios in dark mode only | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021704 | UI Layout Is Broken Across Multiple Sections on Home and Investment Screens IOS only | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021657 | User level is not recalculated after Admin increases XP beyond the level threshold | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021652 | Admin changes to user Points and XP are not saved or reflected after updating the user | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021646 | Edit User form fields are not visible in Light Mode and Large unexpected blank space appears at the bottom | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021645 | Admin can save non-video URLs as an external video source | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021644 | Stock change percentage is not calculated based on the last saved stock price after updating the price | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021634 | Fin-Game logo/text is cut off on app entry | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021633 | iOS back navigation does not work from login selection screen | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021630 | Admin Dashboard Android quiz status text disappears after selection | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021629 | Admin Dashboard iOS quiz fields text color is invisible | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021628 | Android shows splash screen every time app is reopened from background | Regression Testing | Code Error | Done | Sprint 1 |
| BUG-021615 | Quiz reward coins are not awarded after successful quiz completion | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021611 | Points are not awarded after a successful stock purchase | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021609 | Keyboard covers the stock price field while editing a stock in the Admin Dashboard | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021607 | Uploaded videos are saved successfully but become unplayable when the video base path changes | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021600 | Market Price section is not displayed when the user taps on it | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021593 | Application performance significantly degrades on lower-spec Android device during navigation | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021592 | Some Videos completion status and reward are not updated immediately after completing a lesson | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021591 | Learning Streak calendar displays only 30 days for August instead of 31 so check for the months with 31 and 30 | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021537 | notifications switch not working | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021476 | admin cant navigate or log out from admin settings page | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021475 | logging out from a device makes other devices logged out | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021474 | simulator points resets | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021473 | admin cant publish a video | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021472 | user progress is not synced properly | Functional Testing | Enhancement | Done | Sprint 1 |
| BUG-021469 | user dosent redeem full quiz promised points | Functional Testing | Enhancement | Done | Sprint 1 |
| BUG-021468 | items can't cant be seen when keyboard is out | Functional Testing | Enhancement | Done | Sprint 1 |
| BUG-021450 | leaderboard point not synced with account points | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021448 | video thumbnail is not visible | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021446 | video playback from the last watched point | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021445 | muliple menu tabs opened when clicking repeatedly on menu icon | Functional Testing | Code Error | Done | Sprint 1 |
| BUG-021439 | password reset instructions are sent for an unregistered emails. | Functional Testing | Code Error | Done | Sprint 1 |

## Selected defects — detail

### BUG-021534 — feature 2.1 missing info
**Stage:** Requirements validation · **Label:** Missing Requirement · **Status:** Backlog  

in feature 2.1 the edge cases in page 12 are:  Edge Cases:  ● Video exceeds size limit → system rejects and shows error.  ● Invalid format → system rejects upload.      edge cases does not specify video size limit and supported and unsupported file format

### BUG-023010 — At Complete Your Profile - Parent Phone field accepts phone numbers with invalid length without validation
**Stage:** Functional Testing · **Label:** Code Error · **Status:** Done  

Description:  In the profile completion flow, the Parent Phone field on the Extra & Referral page is optional. However, when the user enters a phone number with less than 11 digits or more than 11 digits, the system accepts the value and completes the profile successfully.     The system should validate the entered phone number length and notify the user that the phone number must contain exactly 11 digits.     Steps to Reproduce:      1.  Open the application.  2.  Navigate to the Profile Details page.  3.  Click on the Edit (pen) icon in the top-right corner.  4.  Complete requirements in id

### BUG-023009 — At Complete Your Profile - Academic Year dropdown displays school levels when University is selected in Education/Work
**Stage:** Functional Testing · **Label:** Code Error · **Status:** Done  

Description:  In the Profile section, the Academic Year dropdown should display values based on the selected Education/Work type.  Currently, when the user selects "University" in the Education/Work dropdown, the Academic Year dropdown still displays school-level options (Kindergarten, Primary, Preparatory, Secondary) instead of university academic years.     Steps to Reproduce:      1. Open the application.  2. Navigate to the Profile section.  3. Click the pen icon ( Top right )  4. Proceed with the profile completion steps until reaching the Education/Work     section.  5. Select "Universit

### BUG-021715 — Videos Do Not Grant Points or Update Completion Status on iOS
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  On iOS, video completion tracking is not working. After the user watches any video until the end, the video is not marked as completed and the configured reward points are not added.  Steps to Reproduce:         1. Launch the application on an iPhone.  2. Login with a valid user account.  3. Navigate to the Video Library.  4. Open any available video.  5. Watch the video until the end.  6. Check the video completion status.  7. Check the user's points balance.  Actual Result:         * The video remains uncompleted / unwatched after finishing it.  * No points are awarded to the u

### BUG-021713 — Incorrect Video Upload Behavior When Adding the First Lesson to a Course on iOS and Android
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  When creating a new course and attempting to add a video to the first lesson, the video upload action behaves incorrectly on both iOS and Android.  Steps to Reproduce:      1. Login to the mobile application.  2. Start creating a new Course.  3. Add the first Lesson.  4. Tap Add/Upload Video.  5. Observe the behavior on iOS and Android.  Actual Result:      * iOS: Tapping Add/Upload Video does not trigger any action, and the user    remains on the same screen.  * Android: Tapping Add/Upload Video navigates the user to a page displaying    videos already available within existing 

### BUG-021710 — Standalone Videos Do Not Grant Coins or Update Watch/Completion Status
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  Videos that are published as standalone content and are not assigned to any category do not trigger the expected reward and completion behavior after being watched.  Steps to Reproduce:         1. Login to the mobile application.  2. Navigate to the Video Library.  3. Open a video that is not assigned to any category.  4. Watch the video until completion.  5. Check the user's coin balance.  6. Reopen or review the video status.  Actual Result:         * No coins are awarded after completing the standalone video.  * The video is not marked as Watched/Completed.  * The system behav

### BUG-021709 — Icons Disappear After Tapping on iOS in Both Light and Dark Modes
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  Some icons disappear from the UI immediately after the user taps on them. The issue is reproducible on iOS in both Light Mode and Dark Mode.  Steps to Reproduce:         1. Launch the application on an iPhone 15.  2. Navigate to the affected screen.  3. Verify that the icons are initially visible.  4. Tap any affected icon.  5. Observe the icon after the tap.  6. Repeat the same steps in both Light Mode and Dark Mode.  Actual Result:  The tapped icon disappears from the UI after interaction.  Expected Result:  The icon should remain visible after tapping and should only reflect t

### BUG-021708 — Profile Identity Data Is Cleared When Navigating Back from Contact Step in andriod and ios
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  Previously entered data in the Identity step of the Complete Profile flow is cleared when the user proceeds to the Contact step and then navigates back.  Steps to Reproduce:         1. Login to the application.  2. Navigate to Complete Profile.  3. On Step 1 – Identity:   * Select an avatar.  * Enter/select a Date of Birth.  * Select a Gender.   1. Tap Next to navigate to Step 2 – Contact.  2. Tap Back to return to Step 1 – Identity.  3. Observe the previously entered data.  Actual Result:  The previously selected Identity data is cleared after navigating back:      * Selected Av

### BUG-021707 — Date of Birth Year Picker Jumps Between Years While Scrolling in ios in dark mode only
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  The Date of Birth year picker behaves incorrectly when the user scrolls through the available years. The selected year changes/jumps unexpectedly while navigating the year list, making it difficult to select the intended birth year.  Steps to Reproduce:            1. Login to the mobile application.  2. Navigate to Profile.  3. Open Profile Details / Complete Profile.  4. Tap the Date of Birth field.  5. Tap the displayed year to open the year selection list.  6. Scroll through the available years.  7. Observe the selected year while scrolling.  Actual Result:  The year selection

### BUG-021704 — UI Layout Is Broken Across Multiple Sections on Home and Investment Screens IOS only
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

Description:  Multiple UI sections are displaying broken layouts after the latest changes. Text, buttons, and card content are clipped, overlapping, or extending outside their containers.  Affected Areas:               * Home – Welcome Back banner  * Home – Video Library card  * Home – Quizzes card  * Home – Simulation card  * Investment – Total Account Value / Unrealized P&L card  Steps to Reproduce:               1. Login to the mobile application.  2. Navigate to the Home screen.  3. Scroll through the Home page sections.  4. Observe the Welcome banner, Video Library, Quizzes, and Simulatio

### BUG-021657 — User level is not recalculated after Admin increases XP beyond the level threshold
**Stage:** Regression Testing · **Label:** Code Error · **Status:** Done  

When the Admin manually adds points or XP to a user from the Admin Dashboard, the updated values are reflected successfully in the user account. However, the user’s level does not change after the XP exceeds the configured level threshold.  For example, the user’s XP exceeds 500, but the user remains on the previous level.  Preconditions:      * Admin is logged in.  * A user account exists with XP below the next level threshold.  * The next level threshold is configured as 500 XP.  Steps to Reproduce:      1. Open the Admin Dashboard.  2. Navigate to User Management.  3. Select a user whose XP

### BUG-021652 — Admin changes to user Points and XP are not saved or reflected after updating the user
**Stage:** Functional Testing · **Label:** Code Error · **Status:** Done  

Description:  When the Admin edits a user and enters new values in the Points and XP fields under Audited Points Adjustment, the Save action completes, but the entered values are not applied to the user account.  Steps to Reproduce:            1. Login to the Admin Dashboard.  2. Open User Management.  3. Select any user.  4. Open the Edit User screen.  5. Enter a new Points value, for example 500.  6. Enter a new XP value, for example 500.  7. Tap Save.  8. Return to the users list or reopen the same user.  Actual Result:  The user retains the previous Points and XP values. The entered adjust

### BUG-021646 — Edit User form fields are not visible in Light Mode and Large unexpected blank space appears at the bottom
**Stage:** Functional Testing · **Label:** Code Error · **Status:** Done  

Edit User form content is not clearly visible in Light Mode on Android Admin Dashboard  large blank space appears at the bottom of the Edit User form while scrolling  Description:  When the Admin opens the Edit User screen while the application is using Light Mode, some form labels, entered values, borders, and controls appear with very low contrast against the white background, making them difficult or impossible to read.     When the Admin scrolls to the end of the Edit User form, a large unexpected empty area appears between the form content and the action button  Steps to Reproduce:       

### BUG-021645 — Admin can save non-video URLs as an external video source
**Stage:** Functional Testing · **Label:** Code Error · **Status:** Done  

When the admin selects External Link as the video source, the system accepts and saves any HTTP/HTTPS URL without verifying that it points to a supported video resource.  For example, a Bing image search URL can be saved successfully as a video URL. However, when the user opens the learning content, the video cannot be played.  Preconditions:      * Admin is logged in.  * Admin has access to Video Management.  Steps to Reproduce:         1. Open the Admin Dashboard.  2. Navigate to Video Management.  3. Create or edit a video.  4. Select External Link as the video source.  5. Enter a non-video

