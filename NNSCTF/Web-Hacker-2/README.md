# NNSCTF – Web Hacker 2
![Challenge description](images/01-challenge-description.png)
## Challenge Overview
- **Platform:** NNSCTF
- **Category:** Web
- **Difficulty:** Beginner
- **Points:** 56

**Description:**

> Never hacked a website before? Start here.

The challenge introduces basic web application security concepts, with a focus on identifying and exploiting weaknesses in how an application handles user-controlled parameters and access permissions.
___
## Investigation

### 1. Inspecting the Web Application

I started by examining the challenge's main page. The application provided an introductory page explaining that the objective was to investigate how its URL parameters could be manipulated.

![02-main-page.png](images/02-main-page.png)

While inspecting the page and intercepting its HTTP requests using Burp Suite, I noticed that the URL contained a `page` parameter.

![03-initial-page-request.png](images/03-initial-page-request.png)

The relevant request was:

```http
GET /intro?page=1 HTTP/2
```

The `page` parameter appeared to determine which page the application would display. I decided to modify its value from `1` to `2` to investigate whether I could access the next page.

The modified request was:

```http
GET /intro?page=2 HTTP/2
```

After forwarding the request, the application successfully displayed the second page, which introduced the next part of the challenge.
___
### 2. Understanding IDOR

The second page introduced **Insecure Direct Object Reference (IDOR)**, a vulnerability that occurs when an application allows users to access resources by manipulating identifiers without properly verifying their access permissions.

![04-idor-explanation.png](images/04-idor-explanation.png)

The challenge explained that the server did not properly verify whether a user was authorised to access the requested resource.

It also provided a hint to investigate the `admin` user, suggesting that accessing another user's information might reveal something useful.

I selected **Go to challenge**, which redirected me to the boarding-pass functionality of the application.
___
## Exploitation

### 3. Inspecting the Boarding Pass Request

The application then displayed a boarding pass belonging to **John Doe**.

To understand how the application retrieved this information, I inspected its HTTP requests using Burp Suite.

I identified a GET request to an API endpoint containing the username `john`.

![05-john-boarding-pass-request.png](images/05-john-boarding-pass-request.png)

The relevant request was:

```http
GET /api/boarding-pass/john HTTP/2
```

The endpoint used the username as part of the URL to identify which user's boarding pass should be retrieved.

![06-john-boarding-pass.png](images/06-john-boarding-pass.png)

This was an important observation because the username was directly included in the request URL. If the server relied solely on this supplied identifier without checking the authenticated user's permissions, it could allow access to another user's information.

Since the challenge had already hinted at the `admin` account, I decided to test whether changing the username would allow me to retrieve the administrator's boarding pass.
___
### 4. Accessing the Admin Boarding Pass

I modified the username in the API request from `john` to `admin`.

**Original request:**

```http
GET /api/boarding-pass/john HTTP/2
```

**Modified request:**

```http
GET /api/boarding-pass/admin HTTP/2
```

![07-admin-boarding-pass-request.png](images/07-admin-boarding-pass-request.png)

I then forwarded the modified request to the server.

The server returned an `HTTP/2 200 OK` response containing the administrator's boarding-pass information in JSON format.

![08-admin-api-response.png](images/08-admin-api-response.png)

The response included the administrator's boarding-pass details, with the flag embedded in the `toName` field.

The application also displayed the retrieved information as a boarding pass, confirming that the modified request successfully accessed the administrator's data.

![09-admin-boarding-pass.png](images/09-admin-boarding-pass.png)
___
### 5. Flag Retrieval

The flag was successfully retrieved from the administrator's boarding-pass information.

**Flag:**

```
NNS{y0u_4r3_n0w_1337_hacKeR_iNdeeD}
```
___
## Key Takeaways

This challenge demonstrated an **Insecure Direct Object Reference (IDOR)** vulnerability, which occurs when an application allows users to access resources by manipulating identifiers without properly enforcing authorization checks.

In this challenge, the boarding-pass API used a username in the URL to identify the requested resource. By changing `john` to `admin`, I was able to retrieve another user's boarding-pass information without the server properly verifying whether I was authorized to access it.

This type of weakness is closely associated with **Broken Object Level Authorization (BOLA)** in API security, where an API fails to enforce appropriate access controls when users request specific objects.

To prevent this vulnerability, applications should enforce server-side authorization checks for every request involving protected resources. Access permissions should be determined using the authenticated user's identity and authorization context, rather than relying on a username or object identifier supplied in the request.
