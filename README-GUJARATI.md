# KANIYA TIFFIN HISAB — Flutter Android project

Package: `com.kaniyatiffin.hisab`  
Firebase project: `kaniya-tiffin-hisab-38de9`

## અગત્યની ફાઇલ
તમારી પોતાની Firebase Console માંથી ડાઉનલોડ કરેલી `google-services.json` ફાઇલ અહીં મૂકો:
`android/app/google-services.json`

આ ફાઇલ અહીં સામેલ નથી, કારણ કે તે તમારી Firebase એપની વ્યક્તિગત configuration છે. ખોટી/બીજા package nameની ફાઇલથી build અથવા Firebase connection નિષ્ફળ જશે.

## GitHub પર મૂકવું
આ ZIP extract કરીને તમામ ફાઇલો તમારી `anilgojiya28-del/kaniya-tiffin-hisab1` repository ના root માં upload કરો. `google-services.json` ને ખાસ `android/app/` માં મૂકો.

## GitHub Actions signing
Play Console માટે પોતાની upload key બનાવવી જરૂરી છે. ક્યારેય keystore અથવા passwords repositoryમાં commit ન કરશો.
GitHub repository → Settings → Secrets and variables → Actions માં નીચેના secrets ઉમેરો:
- `ANDROID_KEYSTORE_BASE64`: upload-keystore.jks નો base64
- `KEYSTORE_PASSWORD`
- `KEY_PASSWORD`
- `KEY_ALIAS`

પછી Actions → Build Android App Bundle → Run workflow. AAB artifact તરીકે મળશે.

આ workflow signing secrets વગર build નહીં કરે. જો હજી keystore ન હોય તો પહેલા upload keystore બનાવો. GitHub Actions Linux runner માં `keytool` ઉપલબ્ધ છે; local PC જરૂરી નથી. Secret બનાવવા માટે GitHub Actions માં one-time key-generation workflow બનાવવાની વધુ સુરક્ષિત રીત પસંદ કરી શકાય છે.

## Firestore data layout
`users/{uid}/customers`
`users/{uid}/entries`
`users/{uid}/finance`

તમારા rules `users/{userId}/{document=**}` UID match કરે તે જરૂરી છે. Admin account Firebase Authentication માં પહેલેથી બનાવો; public account creation UI આ starterમાં ચાલુ છે, એટલે Play Store release પહેલાં account creation બંધ કરીને માત્ર admin sign-in રાખો.

## Included features
- Email/password sign-in
- Area-grouped customer list, map URL launch
- Password re-authentication before customer deletion
- Daily Lunch/Dinner entries, duplicate replacement warning, repeat previous day
- Income/expense records
- Monthly PDF preview / Android print-save-share

## Limitations to finish before Play release
- Customer editing and monthly customer-wise balance/payment collection are not implemented yet.
- Duplicate checking currently happens customer-by-customer during save; review UX can be improved.
- Add a production account-deletion flow and verify privacy/delete URLs.
- Add app icon, screenshots, Data safety declarations, target SDK review, and test on real device.
- Monthly PDF is user-triggered; Android does not silently auto-download a file monthly. Background monthly delivery needs a scheduled backend and user consent.
- Firestore composite indexes may be requested as app features expand.
