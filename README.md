# Particle Shield - firmware releases

Signed and encrypted firmware update files (.psfw) for Particle Shield PCU/PSM boards, read by the
Particle Shield app (installer login, Firmware Update -> Check for update).

* Files are AES-256 encrypted and HMAC-SHA256 signed. They do not contain source code and only
  install on genuine Particle Shield boards; a modified file is rejected by the board.
* `manifest.json` lists the newest released version per board with its size and SHA-256.

(c) Energeia Microgrid Pvt. Ltd.
