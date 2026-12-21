
# Calm-ly
A firefox CSS theme inspired by Firefox Nightly identity and pre-nova aesthetic
<img width="1579" height="1191" alt="Schede orizzontali" src="https://github.com/user-attachments/assets/cf0ce0c4-bda5-4255-8cc6-56b1d0207151" />



## Install

1. In the browser URL bar search for `about:config`, accept any risk.
2. Now look for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
2. Go to `about:profiles`, under the profile for which you want to set the theme, open the folder in the `root folder` line.
3. If there is no `chrome` folder, create one.
4. Copy `userChrome.css` into the `chrome` folder.
5. Restart Firefox.
6. Repeat this operation for every profile in which you want the theme.

## Notes
<img width="1579" height="1191" alt="Schede verticali" src="https://github.com/user-attachments/assets/491a8509-a148-4dfc-9ef7-55e5ca57514c" />

While I attentioned **vertical tabs** I normally don't use them so the extensive tests where not conducted on them, the same goes for more niche features that I don't use and may have forgotten to adapt to the theme. 

This theme was made and tested with the **window density** set to *normal*, I have no idea of how it will perform under others settings.

There is no **userContent.css** as for now, I might think to code on in the future.

The vast majority of the code was **man-written** with the help of AI with the documentation, I'm nowhere near the level of an expert so expect a spaghetti code mess if you want to explore the code.


## Uninstall

To disable, simply turn `toolkit.legacyUserProfileCustomizations.stylesheets` back to `false`.

To delete, return to the `chrome` folder and delete `userChrome.css`.
