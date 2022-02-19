To download a file you need to use the `FileDownloader`.

```java
CurveGDX.fileDownloader
```

`FileDownloader` has method `download(String url, FileHandle downloadTo, ProgressListener progressListener)`

Example:

```java
CurveGDX.fileDownloader.download(
                "https://github.com/JVMFrog/curve-gdx/raw/master/README.md", //File URL
                Gdx.files.external("CurveGDXExamples/README.md"), //FileHandle 
                new FileDownloader.ProgressListener() { //Listener interface
                    @Override
                    public void update(int progress) { //Called during downloading
                        Gdx.app.log("FileDownloader", "File downloading: " + progress + "%"); //Print downloading progress
                    }

                    @Override
                    public void done() { //Called after a successful download
                        Gdx.app.log("FileDownloader", "File downloaded"); 
                    }

                    @Override
                    public void failed(Throwable throwable) { //Called if failed
                        Gdx.app.error("Error", "failed", throwable); 
                    }
                }
        );
```
**Log:**

![image](https://raw.githubusercontent.com/wiki/JVMFrog/curve-gdx/image/FileDownloaderLog.png)
