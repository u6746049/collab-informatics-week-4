# Week 4: XML vs JSON comparison

Team members: Aye Win Hein , Swam Yu Maw , 

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: Stores id and status as attributes of the patient element.
- JSON: Stores id and status as key-value pairs.


## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: Stores allergies as separate allergy elements.
- JSON: Stores allergies as an array of strings, such as ["penicillin", "latex"].

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: ___ characters
- patients.json minified: ___ characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

Indented JSON is larger because it contains extra spaces, indentation and line breaks. A web API usually sends minified JSON because it uses less data.



## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON does not need & for an ampersand. We can write the ampersand directly as & in the string. JSON strings must escape quotation marks, backslashes and control characters such as newlines.

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| Partner A | clinic.patients[0].contact.phone | "555-0142" |
| Partner B | clinic.patients[1].contact.preferredLanguage | "English" |
| ___ | ___ | ___ |
| ___ | ___ | ___ |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

Our team would choose JSON for web applications and APIs because it is lightweight and easy to use with JavaScript. We would choose XML when working with older systems or applications that specifically require XML.
