# Glove Air Guitar

A wearable "air guitar": the player wears a glove on each hand and plays without a real guitar.

- **Pitch:** touching contacts on the gloves with the fingers changes the note that is played.
- **Volume:** an ultrasonic distance sensor sets how loud the sound is.
- **Strum:** an accelerometer detects the strumming movement of the hand.
- **Output:** the sound is played through a speaker connected to the setup.

## How it works

1. The gloves carry contacts made from copper plates, wire and aluminium foil. Touching them with the fingers selects the note.
2. The controller detects which contact is touched and plays the matching note.
3. The ultrasonic sensor measures distance, and the controller turns that distance into a volume level.
4. The accelerometer detects the strumming movement, which triggers the note.
5. The note is played through the speaker at that volume.

## Reference

The idea was based on the [Arduino Air Guitar by Vedika S.](https://share.google/T4iFEsUNfGzfS3Hel) (BlueStamp Engineering student portfolio). That build uses a glove with finger contacts for the strings, an HC-SR04 ultrasonic sensor to pick the pitch, an MPU6050 accelerometer to detect the strum, and a speaker driven by the Arduino.

Like the reference, this version uses an accelerometer to detect the strum. It changes the rest of the design: the finger contacts are made from copper plates, wire and aluminium foil, the fingers choose the note, and the ultrasonic sensor sets the volume instead of the pitch.

## Status

This write-up is based on the project description. Code, circuit details and photos will be added.
