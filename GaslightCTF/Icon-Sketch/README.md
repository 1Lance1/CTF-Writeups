# GaslightCTF – Icon-Sketch

![01-challenge-description.png](images/01-challenge-description.png)
## Challenge Overview
- **Platform:** GaslightCTF
- **Category:** Forensics 
- **Difficulty:** Not specified 
- **Points:** 377

**Description:**

>The challenge provided an image named `icon.png`. The description indicated that the first version of the GaslightCTF icon contained a hidden flag.

___
## Investigation

### 1. Initial File Analysis

I began by examining the supplied image using `file` and `binwalk` to identify its file type and check for potentially embedded data.

These initial checks did not reveal any significant information, so I moved on to inspecting the image's metadata using `exiftool`.

### 2. Analysing the Image Metadata

The metadata contained several fields that appeared to hold encoded information.

The most interesting fields were **Document Name**, **Artwork Title**, and **Title**.

#### Document Name

The Document Name field contained the following Base64-encoded string:

```
dGhlIHBlZSBwZW9wbGUgc2FpZCB0byBkZWNvZGUgYW5kIHB1dCB0aGUgdGl0bGVzIHRvZ2V0aGVy
```

I decoded it using CyberChef's **From Base64** operation, which produced:

```
the pee people said to decode and put the titles together
```

This provided an important clue: the different title fields contained information that needed to be decoded and combined.

#### Artwork Title

The Artwork Title field contained another Base64-encoded string:

```
MmUgMmUgMmUgMmUgMmUgMmUgMmUgMmUgNDMgNTQgNDYgMmUgMmUgMmUgNWYgMmUgNjggMzQgMmUgNWYgMmUgMmUgNzAgNzAgMzAgNzMgMzMgMmUgMmUgMzIgNjIgNWYgMmUgMzEgNzMgMmUgMmUgN2Q=
```

I suspected that this was Base64 because of its character pattern and the trailing equals sign.

After applying CyberChef's **From Base64** operation, the output consisted of hexadecimal-looking values.

![02-artwork-title-base64.png](images/02-artwork-title-base64.png)
___
### 3. Identifying the Encoding

To identify the next encoding, I used dCode's **Cipher Identifier**.

The tool suggested several possible methods, including ASCII Code, XOR Cipher, and Circular Bit Shift. The output also contained pairs of hexadecimal characters, suggesting that hexadecimal decoding was worth investigating.

![03-cipher-identifier.png](images/03-cipher-identifier.png)

I experimented with the suggested decoding methods, including Circular Bit Shift, but this attempt did not produce a meaningful result.

![04-circular-bit-shift-attempt.png](images/04-circular-bit-shift-attempt.png)

I then examined the data using dCode's **ASCII Code** converter. The ASCII decoding produced the same hexadecimal-looking sequence, so it did not reveal any additional information.

![05-ascii-decoding.png](images/05-ascii-decoding.png)
___
### 4. Extracting the First Flag Fragment

I returned to the hexadecimal-looking output obtained from the Artwork Title and applied CyberChef's **From Hex** operation.

This produced the following partial text:

~~~
........CTF..._.h4._..pp0s3..2b_.1s..}
~~~

![06-artwork-title-hex-decoding.png](images/06-artwork-title-hex-decoding.png)

Although several characters were still missing or unreadable, the output revealed identifiable portions of the flag, including `CTF`, `h4`, `pp0s3`, and `2b`.

This was the first fragment needed to reconstruct the flag.
___
### 5. Decoding the Title Metadata

I then examined the separate **Title** metadata field, which contained another Base64-encoded string:

```
dHpob3J0c2cuLi57cjUuZy4uZy5oZi4uLi4ud18uLi5rLi5oPy4=
```

After decoding it using CyberChef's **From Base64** operation, I obtained:

```
tzhortsg...{r5.g..g.hf.....w_...k..h?.
```

The output was still partially obscured, so I experimented with different ROT variations. These attempts did not produce a meaningful result.

I then tried the **Atbash cipher**, which replaces each letter with its corresponding letter from the opposite end of the alphabet.

The resulting output was:

```
gaslight...{i5.t..t.su.....d_...p..s?.
```

![07-title-atbash-decoding.png](images/07-title-atbash-decoding.png)

This revealed another portion of the flag, including the `gaslight` prefix and several characters within the flag body.
___
### 6. Combining the Decoded Fragments

At this point, I had two separate decoded outputs.

**Artwork Title (From Hex):**

```
........CTF..._.h4._..pp0s3..2b_.1s..}
```

**Title (Atbash):**

```
gaslight...{i5.t..t.su.....d_...p..s?.
```

Neither output revealed the complete flag independently. However, comparing the readable characters in both fragments allowed me to identify the missing portions and reconstruct the complete flag.

The reconstructed flag was:

```
gaslightCTF{i5_th4t_supp0s3d_2b_p1ss?}
```
___
## Flag Retrieval

The flag was successfully reconstructed by combining the decoded information from the Artwork Title and Title metadata fields.

**Flag:**

`gaslightCTF{i5_th4t_supp0s3d_2b_p1ss?}`
___
## Key Takeaways

This challenge demonstrated how image metadata can contain multiple layers of encoded information.

The initial metadata inspection revealed that the Document Name, Artwork Title, and Title fields were not ordinary descriptive values. Instead, they contained clues and encoded information that needed to be examined individually.

The challenge involved several techniques:
- **Base64 decoding** to extract the underlying metadata values.
- **Hexadecimal decoding** to reveal the first flag fragment.
- **Atbash decoding** to recover another portion of the flag. 
- **Fragment comparison** to reconstruct the complete flag. 

The main lesson was to inspect metadata fields individually and consider how multiple encoded values may relate to one another. A single decoded output may not reveal the complete answer, but comparing separate results can expose the information needed to solve the challenge.
