# NNSCTF – Simon
![Challenge description](images/01-challenge-description.png)

## Challenge Overview
- **Platform:** NNSCTF
- **Category:** Web 
- **Difficulty:** Beginner
- **Points:** 58 

**Description:**

> You are Simon. Simon must select the optimal seat for his upcoming flight!

The challenge provides a simulated airline seat-selection application. The objective is to investigate how the application handles seat selection and determine whether its restrictions can be bypassed.
___
## Investigation

### 1. Inspecting the Seat Selection Interface

I began by examining the application's seat-selection page to understand how the booking process worked.

The interface displayed an aircraft seating arrangement consisting of multiple rows, with four seats per row. Individual seats were identified using a row number and a corresponding letter, such as `5B`.

![Seat selection interface](images/02-seat-selection-interface.png)

While examining the available seats, I noticed that the front four rows were reserved for **NNS Air Plus** members. These premium seats were not selectable through the normal booking interface.

The application allowed me to select seats from the regular seating section, so I chose seat `5B` to investigate how the application processed the selection.

At this point, I wanted to determine whether the seat restrictions were enforced by the server or simply handled by the client-side interface.
___
## Exploitation

### 2. Intercepting the Seat Selection Request

I used **Burp Suite Proxy** to intercept the HTTP request generated when selecting a seat.

The application sent a POST request to the `/save` endpoint. Its request body contained a JSON object specifying the selected seat.

The original request body was:

```json
{
    "seat": "5B"
}
```

![Original seat selection request](images/03-original-seat-selection-request.png)

This showed that the selected seat was submitted through a client-controlled `seat` parameter.

Since the application appeared to rely on this value to determine the selected seat, I decided to investigate whether modifying it would allow me to select one of the restricted NNS Air Plus seats.
___
### 3. Modifying the Seat Selection Parameter

I sent the intercepted request to **Burp Suite Repeater**, allowing me to modify the request and observe how the server handled different seat values.

I changed the original `seat` value from `5B` to `3B`:

```json
{
    "seat": "3B"
}
```

Seat `3B` was located within the restricted premium seating section, which I had been unable to select through the normal interface.

I then sent the modified request to the server.

The server returned an `HTTP/2 200 OK` response containing the following JSON:

```json
{
    "ok": true,
    "seat": "3B",
    "flag": true
}
```

The response confirmed that the server accepted the modified seat selection and returned `flag: true`.

![Modified seat request and response](images/04-modified-seat-request-response.png)

This indicated that the application was not properly enforcing the premium-seat restriction on the server side. Although the normal interface prevented selecting these seats, modifying the submitted seat value allowed the restriction to be bypassed.
___
### 4. Retrieving the Flag

After sending the modified request, the application successfully recognised seat `3B` as the selected seat.

The page also displayed a confirmation message titled **Your NNS Air Plus flag benefit**, containing the challenge flag.

![Premium seat flag](images/05-premium-seat-flag.png)

**Flag:**

```
NNS{w3_Wi5h_yoU_4_pleasant_fligHt_W1tH_Nns_air}
```
___
## Key Takeaways

This challenge demonstrated a **business logic vulnerability involving insufficient server-side validation**.

The application restricted premium-seat selection through its normal user interface. However, the server accepted a modified seat identifier supplied directly through the HTTP request.

By changing the `seat` parameter from `5B` to `3B`, I was able to select a premium seat that was otherwise unavailable through the normal booking process.

The main lesson was that **client-side restrictions should never be relied upon to enforce security or authorization rules**. Users can modify HTTP requests before they reach the server, meaning any security-sensitive conditions must be independently validated on the server side.

To prevent this type of vulnerability, applications should enforce server-side validation for every seat-selection request. This should include verifying seat availability, the selected seat's classification, and whether the authenticated user is eligible to book that seat.

A server should reject requests that attempt to select restricted seats without the required permissions, regardless of what the client interface allows.
