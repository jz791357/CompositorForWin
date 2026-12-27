Compositor for Windows — M1 portable test build (self-contained, no install needed)

RUN
  Double-click Compositor.exe.
  If nothing opens, run "Start-Diagnostics.bat" (it keeps the console open and shows
  the error), then check the log at %LOCALAPPDATA%\Compositor\startup.log.

VM / no GPU acceleration
  If the window still fails to appear, run "Start-SoftwareRendering.bat" which forces
  WPF's software rasterizer (some virtual machines expose no usable 3D device).

This is a pre-release milestone build (M1): layers, masks, blend modes, brush/eraser/
move, .comp open+save (compatible with the macOS original), PNG/JPEG export, rulers
and guides. Known gaps (M2+): free transform, selections, text/shapes, drag-reorder,
thumbnails, keyboard remapping.

WHICH BUILD AM I RUNNING?
  The status bar (bottom right) and Help > About show the build commit, e.g.
  "commit 1234abcd run 567". Compare with the run you downloaded on GitHub.
  After File > New Canvas, the Layers panel must list a "Background" layer —
  an empty list means an older build.

IF SOMETHING DOES NOT WORK
  Try the action once, then send the log at
  %LOCALAPPDATA%\Compositor\startup.log (paste the path into Explorer's
  address bar). It records the build id, tool actions and any errors.
