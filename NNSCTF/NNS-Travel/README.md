# NNSCTF – NNS Travel
![Challenge description](images/01-challenge-description.png)
## Challenge Overview
- **Platform:** NNSCTF
- **Category:** Web
- **Difficulty:** Beginner
- **Points:** 58

**Description:**

> NNS Air has launched a new travel agency, NNS Air Travel Agency. The objective is to retrieve the tickets ordered for the user.

The challenge provides the location of the flag at `/flag.txt`.
___
## Investigation

### 1. Inspecting the Web Application

I started by inspecting the web application's page source, but did not identify anything particularly useful.

I then moved on to inspecting the application itself, looking for user-controlled inputs that could potentially interact with the server.

The NNS Air Travel Agency homepage contained a **Booking Reference** input field, which was used to retrieve a user's booking information.
![02-nns-travel-homepage.png](images/02-nns-travel-homepage.png)

The booking reference field appeared to accept six characters and automatically convert alphabetic characters to uppercase.
___
### 2. Intercepting the HTTP Request

I used Burp Suite to intercept the request generated when submitting a booking reference.

The application sent an HTTP POST request to the `/get-file` endpoint. The `pnr` parameter contained the booking reference, which was used to identify the corresponding JSON file.

![03-initial-booking-request.png](images/03-initial-booking-request.png)

The relevant part of the request was:

```
POST /get-file?pnr=ABCEDF.json HTTP/2
```

This revealed that the application was using the supplied booking reference to determine which JSON file to retrieve.

Since the filename was controlled through a request parameter, I decided to investigate whether the parameter could be manipulated to access files outside the intended directory.
___
## Exploitation

### 3. Exploiting Path Traversal

I sent the intercepted request to **Burp Suite Repeater**, allowing me to modify the request parameter and observe the server's response.

The original parameter:

```
pnr=ABCEDF.json
```

was replaced with:

```
pnr=../../flag.txt
```

![04-path-traversal-request.png](images/04-path-traversal-request.png)

The `../` sequence instructs the filesystem to navigate one directory level upwards. By chaining multiple traversal sequences, an attacker can attempt to access files outside the application's intended directory, provided that the application does not properly validate or restrict the requested file path.

I then sent the modified request using Burp Suite Repeater.
___
### 4. Retrieving the Flag

The server processed the modified request and returned an HTTP response containing the contents of the requested file.

![05-flag-retrieval.png](images/05-flag-retrieval.png)

The response confirmed that the path traversal vulnerability could be used to retrieve the flag from `/flag.txt`.

**Flag:**
```
NNS{Wh00ps_y0U_FoUnD_4_P47H_7raV3Rsal_1n_My_Cod3}
```
___
## Key Takeaways

This challenge demonstrated a **Path Traversal vulnerability**, which occurs when an application allows user-controlled input to influence file paths without sufficient validation or access restrictions.

An attacker may exploit this weakness using directory traversal sequences such as `../` to access files outside the application's intended directory.

To prevent this vulnerability, applications should avoid directly using untrusted input in filesystem paths. Where file selection is necessary, they should use predefined identifiers, enforce strict allowlists, and validate resolved paths against an approved directory boundary.
