![Challenge description](images/challenge.png)

## Challenge Overview
- **Platform:** K17 CTF
- **Category:** OSINT
- **Difficulty:** Beginner
- **Points:** 100

**Description:**

> Can you find where I took this photo? (I got drenched btw)
> 
> Identify the names of the two roads at the intersection shown in the photograph. Submit them in the format `K17{street1, street2}`, without the street type suffixes.

___
## Investigation

### 1. Identifying the Location

The first step was to examine the photograph for recognisable landmarks, building names, road signs, and other geographical clues.

![Original photograph](images/rainier-photo.png)

One of the most noticeable details was the building on the left side of the photograph. By zooming in on the signage, I identified the building as **North Bridge Centre**.

This provided a useful starting point for narrowing down the location to the surrounding area.

![North Bridge Centre](images/north-bridge-centre.png)

### 2. Verifying the Location

After identifying North Bridge Centre, I searched for the building on Google Maps and used Street View to compare the surrounding buildings and road layout with the original photograph.

By examining the intersection and nearby landmarks, I was able to identify the location in front of **HEY! Yakiniku**, near North Bridge Centre.

The surrounding road layout matched the original photograph, confirming the likely location.

![Location verification](images/location-verification.png)
___
### 3. Identifying the Roads

After comparing the road layout with the original photograph, I identified the intersection as the meeting point of:

![Intersection map](images/intersection-map.png)

- Victoria Street
- Middle Road

The challenge required the street names without their road type suffixes, so the final answer used `Victoria` and `Middle`.

![Final location confirmation](images/final-location.png)
___
## Flag

`K17{Victoria, Middle}`
___
## Conclusion

This challenge demonstrated how publicly available information can be used for image-based geolocation. Identifying a recognisable building provided the initial lead, while Google Maps Street View and map imagery helped verify the surrounding area and determine the correct intersection.
