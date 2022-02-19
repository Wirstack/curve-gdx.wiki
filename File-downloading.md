To download a file you need to use the `FileDownloader`.

```java
CurveGDX.fileDownloader
```

`FileDownloader` has method `download(String url, FileHandle downloadTo, ProgressListener progressListener)`

Example:

```java
CurveGDX.fileDownloader.download(
                "https://github.com/JVMFrog/curve-gdx/raw/master/README.md",
                Gdx.files.external("CurveGDXExamples/README.md"),
                new FileDownloader.ProgressListener() {
                    @Override
                    public void update(int progress) {
                        Gdx.app.log("FileDownloader", "File downloading: " + progress + "%");
                    }

                    @Override
                    public void done() {
                        Gdx.app.log("FileDownloader", "File downloaded");
                    }

                    @Override
                    public void failed(Throwable throwable) {
                        Gdx.app.error("Error", "failed", throwable);
                    }
                }
        );
```
Log:

![image](https://raw.githubusercontent.com/wiki/JVMFrog/curve-gdx/image/FileDownloaderLog.png)
