# GaslightCTF – Good Luck

![01-challenge-description.png](images/01-challenge-description.png)
## Challenge Overview
- **Platform:** GaslightCTF
- **Category:** Miscellaneous 
- **Difficulty:** Not specified
- **Points:** 100

**Description:**

>The challenge provided a single MP3 audio file without any additional hints. The objective was to investigate the audio file and determine whether it contained hidden information.
___
## Investigation

### 1. Initial File Analysis

I began by examining the supplied audio file using several command-line tools:
- `file` – to identify the file type.
- `exiftool` – to inspect available metadata.
- `strings` – to search for readable text within the file. 
- `binwalk` – to identify potentially embedded files or data.

These initial checks did not reveal anything useful.

I also tried several online audio-decoding tools, but they did not produce any meaningful results.
___
### 2. Inspecting the Audio in Audacity

I then opened the MP3 file in **Audacity** to examine its audio waveform.

![02-audio-waveform.png](images/02-audio-waveform.png)

I initially considered reversing the audio to see whether it would reveal a hidden message. However, this approach was unnecessary and did not contribute to solving the challenge.
___
### 3. Analysing the Spectrogram

Instead of focusing only on the waveform, I switched the audio track to **Spectrogram** view in Audacity.

This revealed a sequence of characters embedded in the visual representation of the audio.

![03-spectrogram-flag.png](images/03-spectrogram-flag.png)

The spectrogram displayed the following text:

```
c4n_u_s33_me?_u4ya
```

This was the hidden message required to solve the challenge.
___
## Flag Retrieval

I wrapped the recovered text in the challenge's flag format:

```
gaslightCTF{c4n_u_s33_me?_u4ya}
```

**Flag:**

`gaslightCTF{c4n_u_s33_me?_u4ya}`
___
## Key Takeaways

This challenge demonstrated how information can be concealed within an audio file using steganographic techniques.

Inspecting metadata and searching for readable strings are useful initial steps, but they may not reveal information embedded in the audio signal itself.

Viewing an audio file as a spectrogram can expose visual patterns or text that are not apparent when listening to the audio or examining its waveform.

The key lesson was to consider different representations of a file when investigating potential hidden data.
