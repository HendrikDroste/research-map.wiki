**Problem of translation:**

The publications, are not available in a uniform language. Predominantly they are in German and English. In order for data science applications such as Top2Vec algorithm to successfully process the data, a translation of these is necessary, as they only work on a unified language. We decided to translate all titles, abstracts and keywords into English, because most of the language models are based on this language and therefore a better result can be found.

There were two requirements for a translator. On the one hand a language recognition must be present. On the other hand a translation as good as possible must be produced.

**Selection of the API**

For this two different API come into question. One is DeepL from DeepL SE and the other is Translation AI from Google.

Prototypes were created and tested with both APIs. Our decision then fell to DeepL, because it has a significantly higher quality of translation compared to other translation models. According to blind tests by experts, this is up to 6x better than that of competitors such as Google Translate (1) when translating from German to English. It is true that DeepL only supports 29 languages (2020), in contrast to the 109 languages supported by Google Translate (2). However, since there are no publications in WI that cannot be translated with one of the 29 languages, this does not represent an advantage of the Google Translate API for our application.

**Procedure of the algorithm:**

[Click here for the file](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Translator/translator.py)

Data is loaded from database: **FLK_Data_Lake** and the Collection: **Publication_filled**.

At the beginning it is checked whether a language is already specified for a publication. This is indicated with an abbreviation under lang. In the example below this is **"de "**. This saves an API call for language recognition. If the language is specified and not English, it will be translated directly. If no language is specified, a language detection is executed and if language detection was successful, then "lang" is set to the detected language. And if it is not english it is translated to english accordingly.

The results are loaded to the collection **"publication_filled "** in the attributes **"title_nlp "**, **"abstract_nlp "**, **"keywords_nlp "**. In addition, an attribute **"translated"** is added, which indicates whether the corresponding texts have been translated or whether they are the original strings. Thus a signing of so translated keywords can happen later. If the information is already in English language, they are simply taken over and the Orginaltiteln also again under the 3 attributes stored. Translated contains in this case the value **false**.

![Screenshot_Translator_01](uploads/ef3b87733286274dc59518420d1e0322/Screenshot_Translator_01.png)

*Fig. Example of a translated document from the collection “publication_filled”*


Sources:

- (1) [https://www.deepl.com/de/whydeepl/](https://www.deepl.com/de/whydeepl/)
- (2) [https://www.allesprachen.at/blog/deepl-vs-google-translate/#:~:text=Einen%20gro%C3%9Fen%20Vorteil%20hat%20der,nicht%20mithalten%20(Stand%202022)](https://www.allesprachen.at/blog/deepl-vs-google-translate/#:~:text=Einen%20gro%C3%9Fen%20Vorteil%20hat%20der,nicht%20mithalten%20(Stand%202022)).
