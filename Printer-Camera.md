# Printer Camera

Printers with a camera (such as the Saturn 4 Ultra 16K) can be watched live in GooSlicer.

## Watching
1. Connect to the printer ([Printer Control](Printer-Control)).
2. In the **Printer settings** tab, open the **Camera** fold-out below Advanced settings. The feed starts by itself; the first picture takes a few seconds.
3. **Stop camera** stops it; **Start camera** starts it again.

## Pop out
**Pop out** moves the feed into its own window, which you can move and resize like the Logs window. It opens at the camera's full resolution (1280 × 720 on the 16K), scaled down only if your monitor is smaller.

Close the window, or click **Pop in**, to bring the feed back into the panel.

## Notes
- To save CPU, decoding pauses while the camera panel isn't on screen (for example when another tab is in front) and resumes when you come back. A popped-out window keeps playing.
- Closing the fold-out, stopping the camera or disconnecting turns the printer's stream off again.
- The printer allows two viewers at once. If it reports that the limit is reached, GooSlicer tries the stream anyway, because the printer usually keeps serving it. Restarting the printer resets the count.
- For other players, the stream is RTSP at `rtsp://<printer-ip>:554/video`: H.264, 1280 × 720 at 30 fps, **over UDP only**. TCP transport (e.g. `-rtsp_transport tcp` in FFmpeg) fails.
