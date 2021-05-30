# Kuro Reader and Kuro Reader Pro
Here will be explained some topics regarding the new permission added for Android 11 in version 1.2.6 of the app. The message shown during the permission request is somewhat exaggerated and frightening, and makes many users think that "the app can access all my data, and do whatever it wants"; but it doesn't explain anything else, for example: **all apps in PlayStore that have this permission go through an in-depth security check before being approved**. Please read carefully, it will be a few minutes that will clarify a lot.

  - [What is the "All files access" permission?](#what-is-the-all-files-access-permission)
  - [Can any Play Store app use it?](#can-any-play-store-app-use-it)
  - [But why does XYZ and ABC app access files even without this permission?](#but-why-does-xyz-and-abc-app-access-files-even-without-this-permission)
  - [Can Kuro Reader read all the data from other applications? For example my Gmail? Or my messaging apps (WhatsApp, Telegram, Discord)?](#can-kuro-reader-read-all-the-data-from-other-applications-for-example-my-gmail-or-my-messaging-apps-whatsapp-telegram-discord)
  - [What does Kuro Reader use this permission for?](#what-does-kuro-reader-use-this-permission-for)
  - [What happens if I don't accept this permission?](#what-happens-if-i-dont-accept-this-permission)
  - [Privacy](#privacy)
  - [Contact us](#contact-us)

## What is the "All files access" permission?
It is a permission that allows the app access to read/write all the shared storage of the device, it was introduced on Android 11 to limit undue/unnecessary access to user files. In previous versions of Android, apps get full access to files without having to make it clear to the user.

Source: [Use of All files access (MANAGE_EXTERNAL_STORAGE) permission](https://support.google.com/googleplay/android-developer/answer/10467955)

## Can any Play Store app use it?
No. Only apps that were previously manually checked by the Play Store team, and that developer proved that this permission was really necessary.

![Access app-specific files](https://kurotoshiro.com.br/wp-content/uploads/2021/05/verification.png)

Source: [Use of All files access (MANAGE_EXTERNAL_STORAGE) permission](https://support.google.com/googleplay/android-developer/answer/10467955)

## But why does XYZ and ABC app access files even without this permission?
Probably the app in question is targeted to Android 10 (API level 29) or earlier, and is running on Android 11 in backward compatibility mode. Starting in November 2021, all new updates for these apps must be targeted to android 11 and will eventually need to add these permissions if they want to continue accessing all your files.

Source: [New Android App Bundle and target API level requirements in 2021](https://android-developers.googleblog.com/2020/11/new-android-app-bundle-and-target-api.html)

## **Can Kuro Reader read all the data from other applications? For example my Gmail? Or my messaging apps (WhatsApp, Telegram, Discord)?**
**No**. The app is allowed to **access only the shared storage of the device** (the same files that can be accessed by any file manager). The data data of the other applications are stored encrypted in a dedicated storage, and accessible only to the app that created them.

![Access app-specific files](https://kurotoshiro.com.br/wp-content/uploads/2021/05/internal_data.png)

Sources: [Access app-specific files](https://developer.android.com/training/data-storage/app-specific),  [Overview of shared storage](https://developer.android.com/training/data-storage/shared)

## What does Kuro Reader use this permission for?
* List files from folders during library sync
* Read comics files
* List and display the images from folders in the "Open as comic" feature
* Save (write) the edited files in the "Metadata Editor" feature (PRO version)
* Save (write) the images using the "Save Image" feature (PRO version)
* Delete the files using the "Delete real file" feature in the Library

## What happens if I don't accept this permission?
The application will simply not be able to read any files from the storage. This permission is what allows the application to "see" files copied/downloaded/created by other applications (such as: downloaded by Chrome, copied from the PC). Without the permission, applications can "see" only the files they have created themselves.

## Privacy
Kuro Reader has always been an app that valued the most for user privacy, and we always try to make it as clear as possible when we request a permission. **We do not use any "anonymous data collection" service, advertisements, or other services that may compromise your privacy or personal data**. The only "external connections" with the internet that the application makes are through the "Progress sync with Google Drive" and "Generate from web" (in the comics editor) features, and both need direct user action.

## Contact us
Please feel free to contact us to report bugs, make suggestions or ask any questions.

Email: [contato@kurotoshiro.com.br](mailto:contato@kurotoshiro.com.br)