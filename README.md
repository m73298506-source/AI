

### Part 1: Setup aur API Function (`ask_ai`)

```python
import json

```

> **Line 1:** Python ki built-in `json` module ko import karta hai, jo Python data (dictionaries/lists) ko JSON string mein badalne aur JSON ko waapas Python data mein convert karne ke kaam aata hai.

```python
import os

```

> **Line 2:** Python ki built-in `os` module ko import karta hai, jo environment variables ko access karne ke kaam aata hai.

```python
import urllib.request

```

> **Line 3:** `urllib.request` module import karta hai, jo bina kisi external library ke Python ke zariye internet par HTTP/HTTPS requests bhejne mein madad karta hai.

```python
API_KEY = os.environ.get("GEMINI_API_KEY")

```

> **Line 4:** Environment variable `GEMINI_API_KEY` se Google Gemini API key read karta hai taaki code mein secret API key hardcode na ho.

```python
MODEL = "gemini-3.6-flash"

```

> **Line 4:** Model ka naam variable mein store karta hai, taaki hum batayein ki Gemini ka kaun sa specific version use karna hai.

```python
URL = f"https://generativelanguage.googleapis.com/v1beta/models/{MODEL}:generateContent?key={API_KEY}"

```

> **Line 5:** F-string ka use karke Google API ka poora Web Address (URL) tayyar karta hai, jisme `MODEL` aur `API_KEY` variables ki values auto-insert ho jati hain.

```python
def ask_ai(question):

```

> **Line 6:** `ask_ai` naam ka ek function define karta hai jo user ka sawal (`question`) parameter ke roop mein leta hai.

```python
    data = {
        "contents": [
            {"parts": [{"text": question}]}
        ]
    }

```

> **Lines 7-11:** Ek nested Python Dictionary `data` banata hai. Yeh Google API dwara mange gaye exact JSON format (schema) ke mutabiq aapke `question` ko arrange karta hai.

```python
    request = urllib.request.Request(
        URL,
        data=json.dumps(data).encode(),
        headers={"Content-Type": "application/json"}
    )

```

> **Lines 12-16:** Ek HTTP Request Object banata hai:
> * `URL`: Jahan request bhejni hai.
> * `data=json.dumps(data).encode()`: `data` dictionary ko pehle JSON text (`json.dumps`) aur phir byte stream (`.encode()`) mein badalta hai kyunki internet par bytes bheje jate hain.
> * `headers`: Server ko batata hai ki bhejha gaya data JSON format mein hai.
> 
> 

```python
    with urllib.request.urlopen(request) as response:

```

> **Line 17:** Internet par request bhejta hai aur Google ke server se connection kholta hai. `with` statement yeh ensure karta hai ki kaam khatam hote hi network connection safe tarike se close ho jaye.

```python
        result = json.loads(response.read())

```

> **Line 18:** Server se aaye hue response bytes ko read karta hai (`response.read()`) aur `json.loads()` ke zariye us JSON text ko waapas ek readable Python Dictionary (`result`) mein convert karta hai.

```python
    return result["candidates"][0]["content"]["parts"][0]["text"]

```

> **Line 19:** Google se aaye hue complex nested dictionary response ke andar traverse karke actual jawab (text string) extract karta hai aur function se return kar deta hai.

---

### Part 2: Interactive Main Loop

```python
print("🤖 Simple AI")

```

> **Line 20:** Screen par "🤖 Simple AI" heading print karta hai.

```python
print("Type 'exit' to stop\n")

```

> **Line 21:** User ko instruction print karke batata hai ki program se bahar nikalne ke liye 'exit' type karein (`\n` se ek new line add hoti hai).

```python
while True:

```

> **Line 22:** Ek infinite loop shuru karta hai jo continuously chalta rahega jab tak hum ise zabardasti rokein na.

```python
    question = input("You: ")

```

> **Line 23:** User se terminal par input leta hai, screen par "You: " dikha kar user ke likhne ka wait karta hai, aur input ko `question` variable mein store karta hai.

```python
    if question.lower() == "exit":

```

> **Line 24:** Check karta hai ki kya user ne "exit" (ya "EXIT", "Exit") likha hai. `.lower()` input ko lowercase bana deta hai taaki comparison mein case sensitivity ki wajah se masla na ho.

```python
        print("Goodbye!")

```

> **Line 25:** Agar user ne exit likha ho, toh screen par "Goodbye!" print karta hai.

```python
        break

```

> **Line 26:** `while` loop ko turant khatam (terminate) kar deta hai, jisse program stop ho jata hai.

```python
    try:

```

> **Line 27:** Error-handling block shuru karta hai. Iske andar ka code run hoga, aur agar koi network/API error aata hai toh program crash hone se bachega.

```python
        print("AI:", ask_ai(question))

```

> **Line 28:** `ask_ai(question)` function ko call karke user ka sawal bhejta hai, aur jo AI ka jawab return hota hai use screen par "AI: " ke aage print kar deta hai.

```python
    except Exception as e:

```

> **Line 29:** Agar `try` block ke andar koi bhi error (jaise internet disconnect hona ya galat API key) aata hai, toh yeh use catch karta hai aur error message ko variable `e` mein store kar leta hai.

```python
        print("Error:", e)

```

> **Line 30:** Crash hone ke bajaye screen par simple "Error: " likh kar us error detail (`e`) ko print kar deta hai.



# full code of AI

```

import json
import os
import urllib.request

API_KEY = os.environ.get("GEMINI_API_KEY")
MODEL = "gemini-3.6-flash"

URL = f"https://generativelanguage.googleapis.com/v1beta/models/{MODEL}:generateContent?key={API_KEY}"

def ask_ai(question):
    data = {
        "contents": [
            {"parts": [{"text": question}]}
        ]
    }

    request = urllib.request.Request(
        URL,
        data=json.dumps(data).encode(),
        headers={"Content-Type": "application/json"}
    )

    with urllib.request.urlopen(request) as response:
        result = json.loads(response.read())

    return result["candidates"][0]["content"]["parts"][0]["text"]


print("🤖 Simple AI")
print("Type 'exit' to stop\n")

while True:
    question = input("You: ")

    if question.lower() == "exit":
        print("Goodbye!")
        break

    try:
        print("AI:", ask_ai(question))
    except Exception as e:
        print("Error:", e)


```
