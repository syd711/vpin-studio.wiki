This guide covers positioning the DMD overlay on full-DMD videos played by the frontend (Popper, PinballX or
PinballY) - useful for tables whose DMD content is baked into a backglass/DMD video rather than emulated live.
Several parameters must be set:

- You first need a full DMD video for the table.
![image](https://github.com/user-attachments/assets/80e10777-0400-480a-b314-594ba9d19e16)

- The B2S DMD image must be hidden in backglass manager.
Please note that if your backglass does not contain a B2S DMD, you can skip this point.
![image](https://github.com/user-attachments/assets/4e8c3347-b0ad-4e1a-8155-01bddc82d165)

- As the full video is displayed by the frontend, you have to tell the frontend to keep that screen opened when opening VPX.
This is done in the table popup that you can open from various location, see below how from the backglass manager tab
![image](https://github.com/user-attachments/assets/0eb5faa9-ad7d-4ac0-82d5-c9258cf00126)

- Once done, the DMD position tool will use one frame of your video
![image](https://github.com/user-attachments/assets/1613f9f1-dd6f-4fdd-a04f-477e3682fae4)
