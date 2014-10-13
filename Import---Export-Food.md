The dedicated directory for food import & export is : **/storage/emulated/0/Android/data/ch.glucalc/files/**
<br />
The file must be named : **GluCalc_Foods.csv.glucalc**


Explorateur de fichier: => It works!

file:///storage/emulated/0/Android/data/ch.glucalc/files/GluCalc_Foods.csv.glucalc
mime-type: application/octet-stream

Gmail: => It works!
content://gmail-ls/deepquiet253@gmail.com/messages/294/attachments/0.0/BEST/false
application/glucalc

Email: => It does not work!
content://com.google.android.email.attachmentprovider/1/444/RAW
application/glucalc

https://developer.appcelerator.com/question/154335/android---how-to-open-email-attachment-with-titanium-213

`public File getTempFile(Context context, String url) {
    File file;
    try {
        String fileName = Uri.parse(url).getLastPathSegment();
        file = File.createTempFile(fileName, null, context.getCacheDir());
    catch (IOException e) {
        // Error while creating file
    }
    return file;
}`