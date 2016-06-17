Page last updated 6/17/16.

This is where the video that plays on the app at the beginning is hardcoded:
Line 66 `` String uriPath = "android.resource://" + getPackageName() + "/" + R.raw.presentations; ``.

There are 2 videos in app/java/res/raw: presentationp.mp4 (for photography) and presentations.mp4 (for stars). 