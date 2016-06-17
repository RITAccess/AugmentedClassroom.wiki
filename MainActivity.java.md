Page last updated 6/17/16.

This is where the video that plays on the app on startup is hardcoded (this code is near the beginning):
    
    String uriPath = "android.resource://" + getPackageName() + "/" + R.raw.presentations;
    Uri uri = Uri.parse(uriPath);
    videoView.setVideoURI(uri);.

The first couple of lines set the path, and the third line actually starts playing the video at that path. 

There are 2 videos in app/java/res/raw: presentationp.mp4 (for photography) and presentations.mp4 (for stars). 