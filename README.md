# Pocket Gallery firmware

Signed releases only for the Pocket Gallery 64×64 SHIFT panel on a 4 MB ESP8266 D1 mini
with the 2 MB LittleFS layout. Devices with the updater installed fetch the signed
manifest automatically. Each release contains firmware.bin with a signed trailer
and latest.bin with the matching signed manifest. Do not flash other hardware.

The manifest contains the 8-byte target M64D1FS2, a 32-bit version
(major × 1000000 + minor × 1000 + patch), a 32-bit unsigned image length,
the 32-byte image SHA-256 and a 256-byte RSA PKCS#1 v1.5 SHA-256 signature
over the first 48 bytes. Integers are little endian. The image is followed by
the manifest and its 32-bit length. The firmware pins its own verification key.
