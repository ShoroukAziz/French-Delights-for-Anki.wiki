**Most fields are shared across the four main models:**

|n| Field  | description | Example | mandatory |
| -------------| ------------- | ------------- |------------- |------------- |
|1| Note ID  | auto-generated field through the  [Add note id](https://ankiweb.net/shared/info/1672832404) addon| 73782445724 |yes
|2| word  | the french word |froid | yes |
|3| translation  | the English translation of the word - could have multiple translations separated by a space +any separator | cold | Yes only if the word has double meaning otherwise No  |
|4| type  | the part of speech of the world check [the type field page](todo) to know how to fill it correctly | adjective | Yes if you want the background color to change  |
|5| picture  | Content Cell |  | No |
|6| sound  | the audio file for the french word  | [sound:froid.mp3] | No |
|7| french example  | an example containing the french word | Mes doigts sont tellement engourdis par le froid que je n’arrive pas à jouer du piano. | No (if you have a good [bank](toadd) ) |
|8| english example| a translation of the french example |My fingers are so numb with cold that I can’t play the piano.  | No |
|9| exSound  | the audio file for the french example| [sound:tatoeba_fra_333879.mp3] | No |
|10| IPA  | the french word written in international phonetic alphabet | [fʀwa] | No |
|11| mnemonic| A mnemonic of your choice  | | NO |
|12| extra | extra information about the word I personally use it for etymology  | From Old French froit, freid, inherited from Latin frīgidus (“cold”) | NO |
|13| video | **the name ONLY** of a video file that will appear instead of the picture if added must be .ogg| froid.ogg | NO |
|14| Bank | auto-generated list of other examples for the word generated via the [bank](add) addon  | [{"fr": "Il fait froid.", "en": "It’s cold.", "audio": "rec1416233620.mp3"}, {"fr": "Il faisait très froid hier matin.", "en": "It was very cold yesterday morning.", "audio": "tatoeba_fra_8302.mp3"}]| NO if you already have an example added |
|15| doubleMeaning | this field is important for words with douple meaning like (propre - clean) and (propre - own) if you don't want examples of (propre - clean)  to appear in the card of (propre - own) then mark that field in both notes that way while assigning examples to the notes the anglish translation will be taking into consedration too  | y if the world have a douple meaning  or leave it empty otherwise |Yes  only if the word have 2 meanings and you don't wont wrong examples to appear for it |
