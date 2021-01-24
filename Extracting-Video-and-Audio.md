# Using Video Extraction Classes

## Basic Methods

MinecraftMediaLibrary has built-in media classes used to help extract video and audio files from Youtube videos. Take a look at the [YoutubeExtraction](https://github.com/PulseBeat02/MinecraftMediaLibrary/blob/master/src/main/java/com/github/pulsebeat02/extractor/YoutubeExtraction.java) class to find the code which is used to extract such video and audio files necessary in your use case.

The `YoutubeExtraction` class takes in two parameters.
- `String` Youtube Link to the video
- `String` Directory to download into (where the audio/video files should be located)

In order to download the video, call the `downloadVideo()` method and the video file will be installed off from the Youtube Link. If the Youtube Link is invalid (in which the Video ID couldn't be extracted), it will throw an `InvalidYoutubeURLException` containing information about the invalid url.

In order to extract the audio, call the `extractAudio()` method and the audio file will be extracted from the video file. If the video file was not downloaded, it will call the `downloadVideo()` first, and then extract the method as so.

You can override two methods in the class `onVideoDownload()` and `onAudioExtraction()`. These methods are called before the video download and audio extraction so it may be useful for you to use when trying to prepare for another task. Example usage can be found here:
```java
YoutubeExtraction extraction = new YoutubeExtraction("https://www.youtube.com/watch?v=b-Cr0EWwaTk", "C:\\videofiles") {
       @Override
       public void onVideoDownload() {
           System.out.println("Video is Downloading!");
       }
       @Override
       public void onAudioExtraction() {
           System.out.println("Audio is being extracted from Video!");
       }      
};
extraction.downloadVideo();
extraction.extractAudio();
```

## Asynchronous Programming

If you would like to use this method asynchronously (which is STRONGLY recommended), you should take advantage of the `AsyncVideoExtraction` class in order to use a CompletableFuture to perform tasks asynchronously. It is based on the user on which Executor they choose when executing the task. As for a code example, one can be found here:
```java
YoutubeExtraction extraction = new YoutubeExtraction(youtubeUrl, directory); // extractor is a class which implements the AbstractVideoExtractor class
ExecutorService executor = Executors.newCachedThreadPool();
AsyncVideoExtraction async = new AsyncVideoExtraction(extraction);
CompletableFuture.runAsync(() -> async.extractAudio(), executor);
CompletableFuture.runAsync(() -> async.downloadVideo(), executor);
```

## Creating Your Own Extractor Class

Creating your own extraction class is easy as well. Extend the `AbstractVideoExtractor` class and override the necessary methods in order to create your own extractors. 

