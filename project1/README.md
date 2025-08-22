# Caesar Cipher Project

This project implements a simple Caesar Cipher encryption and decryption
tool in Python.\
The Caesar Cipher is a substitution cipher where each letter in the
plaintext is shifted by a fixed number of positions in the alphabet.

## Features

-   Encrypt messages using a Caesar Cipher.
-   Decrypt messages back to plain text.
-   Handles spaces and non-alphabet characters gracefully.

## Example Usage

``` python
text = 'Hello World'
shift = 3
alphabet = 'abcdefghijklmnopqrstuvwxyz'
encrypted_text = ''

for char in text.lower():
    if char in alphabet:
        index = alphabet.find(char)
        new_index = (index + shift) % len(alphabet)
        encrypted_text += alphabet[new_index]
    else:
        encrypted_text += char

print(encrypted_text)  # khoor zruog
```

## License

This project is licensed under the MIT License.
