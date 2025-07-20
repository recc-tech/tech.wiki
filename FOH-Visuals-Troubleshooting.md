This article describes steps you can take to try solving issues you may encounter at the FOH visuals station.

## Table of Contents

- [Function keys are not working as expected](#function-keys-are-not-working-as-expected)
- [Newly-imported images are covered by text boxes, shapes, etc.](#newly-imported-images-are-covered-by-text-boxes-shapes-etc)
- [The slides don't look right (either on the projectors or on the livestream)](#the-slides-dont-look-right-either-on-the-projectors-or-on-the-livestream)
- [Nothing is showing up on the projectors](#nothing-is-showing-up-on-the-projectors)
- [The projectors are flickering](#the-projectors-are-flickering)
- [The NDI output doesn't have a transparent background](#the-ndi-output-doesnt-have-a-transparent-background)
- [Python wants to use your confidential information stored in "recc_tech_mcr_teardown" in your keychain](#python-wants-to-use-your-confidential-information-stored-in-recc_tech_mcr_teardown-in-your-keychain)

## Function keys are not working as expected

You may need to hold `Fn` and then press `Esc`. A little lock icon should pop up.

## Newly-imported images are covered by text boxes, shapes, etc.

This may be an issue with the theme applied to the image. To confirm, try changing it to a blank theme slide (e.g., "RECC Blank" in the "RECC Message" theme). Right-click on the image and then click "Themes." If the unwanted shapes disappear, then the problem is due to a theme. In this case, one workaround to this issue is as follows.
1. Locate the theme slide being applied. This can be done by trial and error by going through the themes slides that contain similar shapes to the ones on the newly-imported image, changing the colour of a shape, and checking that newly-imported images now have the updated colour. The previously-imported image may not immediately reflect the change, so re-import the image to be sure.
2. Once you located the theme slide being applied, delete all the unwanted shapes from it. See the article on [[looks and themes|Setting the Appearance of ProPresenter Content (Looks and Themes)#theme]].
    > ⚠️ IMPORTANT ⚠️
    >
    > The "RECC Message" theme is being actively used, so DO NOT clear those theme slides. Other theme slides can be safely cleared because we do not use them.

## The slides don't look right (either on the projectors or on the livestream)

- If there's too much text on one slide, use the reflow editor (near the middle at the top of the page) to split it across multiple slides.
- Check that the correct look is active:
    - "Lyrics" for lyrics
    - "Message Notes" for notes
    - "Scripture" for Bible verses
    - "No NDI" if there's no text to send to the MCR
- If you know you're using the correct look but the slides still don't look right, try editing the theme. See the article on [[looks and themes|Setting the Appearance of ProPresenter Content (Looks and Themes)]] for guidance.

## Nothing is showing up on the projectors

- If the power light on the projector is on:
    - Check that the audience screen is turned on in ProPresenter.
    - Unplug the projector's input cable and plug it back in.
    - Check that the Mac's display settings are correct. There should be a screen called "HDMI Matrix" and it should be extended, not duplicated.
    - Check in ProPresenter's settings that the output is being sent to "HDMI Matrix."
- If the power light on the projector is _not_ on:
    - Press the white ON/OFF button on the side of the projector.
    - Check that the black power switch on the other side of the projector is set to ON.
    - Unplug the projector's power cable and plug it back in.

## The projectors are flickering

- Try turning the power supply (the black box to the right of the visuals computer) off and back on.

## The NDI output doesn't have a transparent background

- Check that the ProPresenter setting for sending an alpha channel is turned on (in Screens > Configure Screens?).
- Check that the slide itself has a transparent background.
- Check that the theme slide used by the current look has a transparent background. See the article on [[looks and themes|Setting the Appearance of ProPresenter Content (Looks and Themes)]] for guidance.

## Python wants to use your confidential information stored in "recc_tech_mcr_teardown" in your keychain

- Sign in to Keychain Access (use the Mac sign-in password).
- Go to login.
- Find and open recc_tech_mcr_teardown entries (there are two: one for planning_center_app_id and one for planning_center_secret).
- > Copy and paste the passwords for each into a text document, making sure to label which password is for planning_center_app_id and which is for planning_center_secret. When prompted for the password, enter the Mac sign-in password. You might be prompted to enter it twice.
- Delete both recc_tech_mcr_teardown entries from Keychain Access after copying and pasting the passwords into a text document.
- Now run the planning centre script again. You will be asked to provide the planning centre app id and secret. Enter the passwords for planning_center_app_id and for planning_center_secret. The script should now execute without a problem.
- > No need to worry about the items deleted in Keychain Access. After entering the planning centre id and secret, Keychain Access will now contain new versions.
