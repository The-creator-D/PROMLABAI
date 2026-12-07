# Run your first remote FLUX.2 job from a phone

Use a phone or tablet to send a PROMLABAI generation job to a compatible computer you own. The connected computer runs FLUX.2 [klein] 4B on its GPU. PROMLABAI charges no generation credits for jobs on your hardware.

## Set up the computer that will generate the image

1. Open [PROMLABAI](https://promlabai.com/) on the generating computer and sign in.
2. Follow the in-app model and companion setup instructions. Generate one image locally to check the setup before using a second device.
3. Keep the computer online with PROMLABAI and its companion available.

## Send one job from your phone or tablet

1. Open PROMLABAI on the second device with the same account.
2. Open **Remote AI** and choose the connected computer that will process the job.
3. Enter a prompt, select the generation settings, and run one image. Confirm it completes before starting an unattended batch.
4. If the computer is missing, check that it is still online, the companion is available, and both devices use the same account. If the local test also fails, use the in-app setup instructions before trying remotely again.

<img alt="Mobile Remote AI panel with the prompt field and generation controls" width="360" src="https://github.com/user-attachments/assets/d23d116f-f10e-4010-95b8-fe988f499c54" />

Once a single job works, use batch generation for variations. PROMLABAI can automatically save PNGs with random seeds during unattended local and remote batches. See the [mobile FLUX.2 workflow screenshot](showcases/README.md#mobile-remote-flux2-on-your-own-gpu) for the controls on a phone.

## Edit the result and explore placement

Open the result in the free browser editor to crop it, add lettering, or compose with layers. Real-ESRGAN restoration is available when you’re working with an image that needs enhancement. Export the version you want to keep.

<img alt="Mobile image editor showing a selected layer with resize handles" width="360" src="https://github.com/user-attachments/assets/4275731b-79e0-4390-bcce-c4a45c6fc7ca" />

If you’re preparing tattoo artwork, see the [3D Studio walkthrough](https://github.com/The-creator-D/PROMLABAI/discussions/2) for illustrated sleeve and back placements. The public Studio preview is read-only. Placing your own artwork on a model and importing compatible rigged human-body GLB models require owner-authorized Studio access. Send access requests to [support@promlabai.com](mailto:support@promlabai.com).

For setup questions, use [PROMLABAI Discussions](https://github.com/The-creator-D/PROMLABAI/discussions). This guide is maintained by the PROMLABAI team.
