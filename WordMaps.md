The following is meant to help clarify what a word map is and help explain what each part of our word map means.

## What is a Word Map?

A word map is a controller that manages all the data regarding words in a document.  When we get a word map for a document, we get a json object that holds information about the word's location on the page, if there are any words before or after that word, and the word's capitalization and punctuation.

## JSON Object Format
### Example Word Map JSON Object
    "wordmaptest": [
            {
                "extension": "崀倓獌",
                "id": -2147483645,
                "next": -2147483644,
                "previous": -2147483646,
                "rect": {
                    "b": 89.33593,
                    "l": 250.68129,
                    "r": 286.1539,
                    "t": 82.32001
                }
            }
        ]
### Object Parts
**Word:** At the top of the object, we have an all lower case version of the word we are retrieving data about. In the example above, the word is "wordmaptest".  For each such word, there is an array of all the occurrences of that word on the page.  For each instance the following data exists:

**Id:** An ID that for this word, which can be used to retrieve the exact instance of the word.

**Next:** The ID for the word which follows this one in the text, if there is one.

**Previous:** The ID for the word which precedes this one in the text, if there is one.

**Rect:** Rectangle which stores the position and bounds of this instance of the word on the page.

**Extension:** One or more unicode characters that store encoded information on special characters and capitalization for this instance of the word.

## Word Map Extension
The extension of a word has all the information about its capitalization and punctuation, encoded into a few characters.  When we create a word's extension, we had to take the information and package it into unicode characters that we then unpackage in OpenAnnotate's front-end.

When looking at the code to create an extension, it's a little confusing how we got there.  This section is to help clarify how we get to the unicode values.

### Extension Diagram

***** Add Image

A good way to think of this is that each table represents a single unicode character.  We only store up to three special characters after a word and up to two special characters before a word.

Here's some extra information to help explain the extension:

**Capitalization Type:**

**0:** No Capitalization [tacos, the]

**1:** All Caps [IMPORTANT, CONSTANT]

**2:** First Letter Capitalized [Jim, Tuesday]

**3:** First letter and a second (arbitrary) letter capitalized [McPherson, MacDonald]

_Capitalization Extension:_ If the Cap. type is 3, then this holds the position of the next capitalized word.

**Special Characters**

_Character Code:_ The integer value of a special character.

_Repetitions:_ The number of times (up to 3 times) a special character repeats itself.

_Status:_ The extension status.  Set to 1 if there are special characters before a word, 0 otherwise.

## Special Characters Character Map
    characterMap = new HashMap<String, Integer>();
		characterMap.put(" ", 0);
		characterMap.put("\n", 1);
		characterMap.put("\t", 2);
		characterMap.put("\r", 3);
		characterMap.put("!", 4);
		characterMap.put("@", 5);
		characterMap.put("#", 6);
		characterMap.put("$", 7);
		characterMap.put("%", 8);
		characterMap.put("^", 9);
		characterMap.put("&", 10);
		characterMap.put("*", 11);
		characterMap.put("(", 12);
		characterMap.put(")", 13);
		characterMap.put("-", 14);
		characterMap.put("_", 15);
		characterMap.put("+", 16);
		characterMap.put("=", 17);
		characterMap.put("`", 18);
		characterMap.put("~", 19);
		characterMap.put("{", 20);
		characterMap.put("}", 21);
		characterMap.put("[", 22);
		characterMap.put("]", 23);
		characterMap.put(";", 24);
		characterMap.put(":", 25);
		characterMap.put("'", 26);
		characterMap.put("\"", 27);
		characterMap.put("\\", 28);
		characterMap.put("|", 29);
		characterMap.put(",", 30);
		characterMap.put(".", 31);
		characterMap.put("/", 32);
		characterMap.put("<", 33);
		characterMap.put(">", 34);
		characterMap.put("?", 35);
		characterMap.put("«", 36);
		characterMap.put("»", 37);
		characterMap.put("µ", 38);
		characterMap.put("°", 39);
		characterMap.put("€", 40);
		characterMap.put("£", 41);
		characterMap.put("§", 42);
		characterMap.put("ƒ", 43);
		characterMap.put("¶", 44);
		characterMap.put("¿", 45);
		characterMap.put("„", 46);
		characterMap.put("¤", 47);
		characterMap.put("¡", 48);
		characterMap.put("•", 49);
		characterMap.put("¨", 50);
		characterMap.put("“", 51);
		characterMap.put("”", 52);
		characterMap.put("¦", 53);
		characterMap.put("…", 54);
		characterMap.put("™", 55);
		characterMap.put("‘", 56);
		characterMap.put("’", 57);
		characterMap.put("¢", 58);
		characterMap.put("©", 59);
		characterMap.put("®", 60);
		characterMap.put("÷", 61);
		characterMap.put("²", 62);
		characterMap.put("³", 63);

## Extension Packaging
Once we get the values for the special characters and capitalization, we have to package them.  Based on the diagram above, we manipulate the bits so that we get three 16 bit integers.  Once we get the three integers, we convert them into unicode characters and add them onto the extension field of the word.

**Bit Manipulation Code***
    int firstChar = 0;
		int secondChar = 0;
		int thirdChar = 0;
		
		int adjustedByte;
		
		adjustedByte = byteList.get(0);
		firstChar = firstChar | adjustedByte;
		adjustedByte = byteList.get(1) << 2;
		firstChar = firstChar | adjustedByte;
		adjustedByte = byteList.get(2) << 6;
		firstChar = firstChar | adjustedByte;
		adjustedByte = byteList.get(3) << 12;
		firstChar = firstChar | adjustedByte;
		adjustedByte = (byteList.get(4) & 0x0003) << 14;
		firstChar = firstChar | adjustedByte;

		adjustedByte = (byteList.get(4) & 0x003C) >> 2;
		secondChar = secondChar | adjustedByte;
		adjustedByte = byteList.get(5) << 4;
		secondChar = secondChar | adjustedByte;
		adjustedByte = byteList.get(6) << 6;
		secondChar = secondChar | adjustedByte;
		adjustedByte = byteList.get(7) << 12;
		secondChar = secondChar | adjustedByte;
		adjustedByte = byteList.get(8) << 14;
		secondChar = secondChar | adjustedByte;

		adjustedByte = byteList.get(9);
		thirdChar = thirdChar | adjustedByte;
		adjustedByte = byteList.get(10) << 6;
		thirdChar = thirdChar | adjustedByte;
		adjustedByte = byteList.get(11) << 8;
		thirdChar = thirdChar | adjustedByte;
		adjustedByte = byteList.get(12) << 14;
		thirdChar = thirdChar | adjustedByte;
		
		char firstUnicodeValue = (char)firstChar;
		char secondUnicodeValue = (char)secondChar;
		char thirdUnicodeValue = (char)thirdChar;
		
		return Character.toString(firstUnicodeValue) + Character.toString(secondUnicodeValue) + Character.toString(thirdUnicodeValue);