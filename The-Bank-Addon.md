# About
When I first started creating a french deck for the top 1000 frequent french word I manually searched and added 1000 example sentences. It was an exhausting job but during doing it I realized that a sentence like **"La démocratie est un mauvais système, mais elle est le moins mauvais de tous les systèmes"** which I initially used for the word "mauvais" could also be used for words like ( démocratie, est, système, mais, elle, moins, de, tous). if only there was a way to go through the other notes containing those words and fill them with the same example!
That's when I first thought of creating this addon. I wanted to embrace my laziness!
 
A few days later, Another problem arose. I noticed that sometimes I associate the whole phrase with the meaning of the world without even understanding anything of it I just remember how it sounds meaning I only know the world in that context! 
well, that wouldn't be a problem if every now and then the example I'm used to is changed. that would be a real challenge. will I recognize the word then?

# The Workflow
in a nutshell:
1. This addon will go through all the french examples you have ( in your [main models](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-Main-Models) and in your [french sentence model](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-French-Sentence-Model)).
2. Then, it'll create a sort of two columns table on the first column it'll list every single word it found in those examples and the other column will have the examples in which every word is mentioned
3. Finally, it will go through all the notes in your main models search the table for each word in each model get the matched examples and adds them to your note. and choose a random example of those examples to be the main example of the note

**here's an example :**
Immagine I only have 8 notes 
* 3 [regular notes](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-Main-Models)  (containing examples).
* A [french sentence note](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-French-Sentence-Model) .
* And 4 regular notes missing examples .
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture1.png?token=AGOGZYXLUP7OFZ3RDEMVEOC6QKCFA"  >  
</p>
<p align="center">
  <img src="https://github.com/ShoroukAziz/Anki-French-Delights/blob/master/screenshots/wiki/Picture2.png?raw=true"  >  
</p>

**The first step:** the addon will collect all the examples so we'll end up with a list like this 
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture3.png?token=AGOGZYULKTECVT7NTTRFYOS6QKCZA"  >  
</p>
**The second step:** will leave us with this table of all the words mentioned in the examples
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture4.png?token=AGOGZYQDDWDINPOLRLQZXNK6QKEA2"  >  
</p>
**Finally,** all the notes missing examples now have examples (some even have two )
<p align="center">
  <img src="https://github.com/ShoroukAziz/Anki-French-Delights/blob/master/screenshots/wiki/Picture5.png?raw=true"  >  
</p>

and one of the already full note has a new example
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture6.png?token=AGOGZYXW2VQICAXSRRD7YKC6QKF2K" width="500px" >  
</p>
Also all the sentences found from step 1 are now added to your [Bank deck in a french sentence model](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-French-Sentence-Model). 

----------

# Use Cases
you can access each of them under the tools menu
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture7.png?token=AGOGZYQD26FRFE3PLRFZFIC6QOHB4" width="300px" >  
</p>

## Update bank and refresh examples
Use this option to collect examples from the [main models](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-Main-Models) and add them to your [french sentence model](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-French-Sentence-Model). This is useful if you have lots of pre-existing notes with examples and you want to add them to the bank to be used in other notes too.

After updating your bank deck with the new [french sentence notes](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-French-Sentence-Model)., all the [main notes](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-Main-Models) will be updated too. to include all the matching examples from the bank.
And, one of those matching examples will be randomly assigned to each note. ([the other examples collected will be added to the bank field in each note](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-shared-fields)). 

**example**
The picture to the left is the before (the note had only one example). After running the command, the result is the picture on the right. 34 examples containing the word "mort" was found. And, a random one of them was selected to be the main example.
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture8.png" >  
</p>


## Refresh examples
This is used to change the example field in your main models it'll pick a random example from the [bank field](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-shared-fields) that has been previously populated by running the  **Update bank and refresh examples** option

**example**
the picture to the left is the before with a specific example. the picture to the right after refreshing the examples with another example.
<p align="center">
  <img src="https://raw.githubusercontent.com/ShoroukAziz/Anki-French-Delights/master/screenshots/wiki/Picture9.png" >  
</p>

## Refresh verbs 
This is  **a still in development**  option to find examples from the bank model that contains verbs conjugations to populate the [verbs conjugations examples fields](https://github.com/ShoroukAziz/Anki-French-Delights/wiki/The-Main-Models) 


# Configuration
TODO