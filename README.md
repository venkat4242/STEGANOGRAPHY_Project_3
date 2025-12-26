# STEGANOGRAPHY_Project_3
📌 LSB Image Steganography using C & BMP Images

This project implements LSB Steganography to hide and extract secret information inside a BMP image using C programming. The hidden data remains visually undetectable as only the least significant bits of image pixels are modified, making it useful for secure data transfer.

🔐 What is Steganography?
Steganography is a method of hiding information inside a carrier file such as an image, audio, or video.
In this project, text data (or a file) is embedded inside a .bmp image without affecting its visible appearance.

🧠 Features
✔ Hide secret text/file into BMP image
✔ Extract hidden data back using decoding program
✔ Magic string verification for secure decoding
✔ No visual difference between input & stego image
✔ Bit-level manipulation using LSB technique

🛠 Technologies Used

C Programming
Structures, File Handling, Pointers
BMP Image Processing
Bitwise Manipulation
LSB Encoding/Decoding

📁 Project Structure
├── main.c
├── encode.c
├── decode.c
├── encode.h
├── decode.h
├── types.h
└── input.bmp / stego.bmp

⚙ Working Overview
🔼 Encoding Process (Hiding Data)

Read source BMP image
Copy BMP header (54 bytes)
Insert:
Magic string length & magic string
Secret file extension
Secret file size
Actual secret data
Modify LSB bits of pixels
Save output as stego.bmp

Command:

./a.out -e input.bmp secret.txt stego.bmp
🔽 Decoding Process (Extracting Data)
Verify magic string
Read extension & size
Extract hidden data byte-by-byte
Save as output text/file

Command:

./a.out -d stego.bmp output
📷 Sample Output
You have chosen Encoding!
Header copied...
Encoding Successful ✔

Enter Magic String: venkatesh.M
Magic string matched ✔
Decoding Successful! → output.txt generated


Output Message Example:

My password is SECRET : venkatesh.M )
Images remain visually same before & after encoding.

##🔭 Applications

Secure text transmission
Digital watermarking
Secret data embedding
Cyber forensics
Authentication data hiding

📌 Limitations

Works best only on BMP (uncompressed) images
Storage capacity limited to image size
No encryption by default (only hidden data)

🚀 Future Scope

Add encryption (AES/RSA) before embedding
Support PNG/JPEG using DCT/DWT
GUI Desktop app / Web interface
Hide audio/video files

📚 What I Learned

From this project, I learned and practiced:
C File Handling
Structures, Pointers & Functions
Bitwise operators & LSB manipulation
Image processing fundamentals
Real-time application development skills
Increased confidence in C programming 💪

🏁 Conclusion

This project successfully hides secret information inside an image without visible distortion, demonstrating how simple LSB bitwise operations can be applied in data security and steganography.
