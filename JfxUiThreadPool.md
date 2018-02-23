# JfxUiThreadPool

The <code>JfxUiThreadPool</code> is a special thread pool for JavaFX usage. It creates an thread via a submit as daemon so you can sure that all threads are finished if the app main window was closed. The Java process will be end regular.

### Background
If you use the normal executer from Java 1.5 concurrency framework the JavaFX app process will ends few minutes after closing main window, but all threads are finished.