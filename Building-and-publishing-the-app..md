
# Android
## Minor changes
If the app includes **minor changes**, you only need to publish a new version. 
1. Increment the expo.version in `app.json`
2. Run `expo publish`
3. Verify that the new version was published in [Google Play Console] (https://play.google.com/console/developers/6086951213569056175/app/4976364768801128832/app-dashboard?timespan=thirtyDays&showKpiMenu=null).

## Major changes
If the app includes **major changes**, you need to build the app again. 

### Build
0. To build the app correctly with push notifications you will need the `google-serivice.json` file referred to in `app.json`. This can be downloaded [here] (https://console.firebase.google.com/project/hover-game/settings/general/android:com.hoverapp.hover)

1. You have to increment expo.android.versionCode in `app.json`
2. Run `expo build:android` and choose 'app-bundle'.


### Upload / Submit to Google Play Store
When the build is finished you need to upload the new build to Google Play Store.

0. You also need the Google Service Account key. Download this [Here](https://console.cloud.google.com/iam-admin/serviceaccounts?project=hover-game) (Google Cloud Platform > Console > Hover-game > IAM & Admins > Service Accounts > In the list download the key  for **hover-game@appspot.gserviceaccount.com**).

1. Run `expo upload:android`. When asked what build you would like to submit choose **The latest build from Expo servers**. 
2. When the build is uploaded, to the internal testing program(you should test it), and when you are ready find the new release and **Copy the track to Production**.  Then Google will review your new submission and hopefully approve it.