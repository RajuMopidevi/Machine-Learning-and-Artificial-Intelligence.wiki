# 1. NLP Lexical Processing
## 1. Introduction to NLP
### 1. Introduction
- Text analytics(NLP) plays a very vital role in today’s era because of the sheer volume of text data that users generate around the world on digital channels such as social media apps, e-commerce websites, blog posts, etc
### 2. NLP: Areas of Application
1. Social Media Analytics
2. Banking and loan Processing
3. Insurance claim processing
4. Customer relationship processing
5. Security and counter-terrorism
6. Computational social science
7. E-Commerce
8. Psychology and cognitive science
### 3. Understanding Text
* ![img](https://i.imgur.com/vWbR5JH.png)
* **Lexical Processing**: 
  - convert the raw text --> words --> sentences or paragraphs
  - In general, we can consider all plural words to be equivalent to the singular form.
  - Lexical processing will treat the two sentences as equal if the “group of words” in both sentences are the same.
* **Syntactic Processing**:
  - Instead of only looking at the words, we look at the syntactic structures, i.e., the grammar of the language
  - Ex: Differentiating between the subject and the object of the sentence, i.e., identifying who is performing the action and who is the person affected by it
  - A question answering system. Ex: Who is the Prime Minister of India?
* **Semantic Processing**: 
  - Lexical and syntactic processing don't suffice when it comes to building advanced NLP applications such as language translation.
  - inferring the word’s meaning to the collection of words that usually occur around it.
  - Understand other semantic relations. Ex: King and Queen are related. Both of these words can be clubbed under the word “Monarch”
* Most of the applications, lexical and semantic processing simply form the “pre-processing” layer of the overall process.
### 4. Text Encoding
  - Computers could handle numbers directly and store them on registers (the smallest unit of memory on a computer). But they couldn’t store the non-numeric characters as is. The alphabets and special characters were to be converted to a numeric value first before they could be stored
  - All the non-numeric characters were **encoded** to a number using a code
  - The first encoding standard that came into existence was the **ASCII (American Standard Code for Information Interchange)** standard, in 1960.
  - **Unicode standard** supports all the languages in the world - both modern and the older ones.
  - Before even beginning with any text processing, you need to know what kind of encoding the text has and if required, modify it to another encoding format.
  - Encoding: ![Imgur](https://i.imgur.com/qRIcAaY.png)
  - The default encoding for strings in python is Unicode UTF-8.
  - [Encoding in ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/05_01_NLP_01.ipynb)
  - ```python
      # create a string
      amount = u"₹50"
      print('Default string: ', amount, '\n', 'Type of string', type(amount), '\n')

      # encode to UTF-8 byte format
      amount_encoded = amount.encode('utf-8')
      print('Encoded to UTF-8: ', amount_encoded, '\n', 'Type of string', type(amount_encoded), '\n')
     ```
### 5. Regular expressions: Quantifiers - I
- [Regular Expression in ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/Regular_Expressions_.ipynb)
- A regular expression is a set of characters, or a pattern, which is used to find substrings in a given string
- Regulars expressions are a language in itself since they have their own compilers
- Used for feature extraction from text, string replacement and other string manipulations
- The `re.search()` method returns a RegexObject if the pattern is found in the string, else it returns a None object
- `re.search(pattern, string).start()` and `re.search(pattern, string).end()` will return the index of the starting and ending position of the match found.
- Quantifiers allow you to mention and have control over how many times you want the character(s) in your pattern to occur.
- four types of quantifiers:
   1. **The ‘?’ operator** : The ‘?’ matches the preceding character zero or one time. It is generally used to mark the **optional presence** of a character.
   2. **The ‘*’ operator** : The ‘*’ quantifier is used to mark the presence of the preceding character **zero or more times**.
   3. **The ‘+’ operator** : The ‘+’ quantifier matches the preceding character one or more times.
   4. **The ‘{m, n}’ operator** : This will match occurrences of the preceding character a fixed number of times
- The only difference between '+' and '*' is that the '+' needs a character to be present at least once, while the '*' does not
### 6. Regular expressions: Quantifiers - II
+ There are four variants of the quantifier :
- {m, n}: Matches the preceding character ‘m’ times to ‘n’ times.
- {m, }: Matches the preceding character ‘m’ times to infinite times, i.e. there is no upper limit to the occurrence of the preceding character.
- {, n}: Matches the preceding character from zero to ‘n’ times, i.e. the upper limit is fixed regarding the occurrence of the preceding character.
- {n}: Matches if the preceding character occurs exactly ‘n’ number of times.
+ '?' is equivalent to zero or once, or {0, 1}
+ '*' is equivalent to zero or more times, or {0, }
+ '+' is equivalent to one or more times, or {1, }
### 7. Comprehension: Regular Expressions
- A whitespace comprises of a single space, multiple spaces, tab space or a newline character (also known as a vertical space)
- **The parentheses** :The quantifier will look for repetition of the group of characters rather than just looking for repetitions of the preceding character. This concept is called grouping in regular expression jargon
- **The pipe operator**: It’s notated by ‘|’. The pipe operator is used as an OR operator. You need to use it inside the parentheses
- **The escape sequence** : It is denoted by a backslash ‘\’, is used to escape the special meaning of the special characters
- **regex flags** :  A flag has a special meaning. For example, if you want your regex to ignore the case of the text then you can pass the 're.I' flag. Similarly, you can have have a flag with the syntax re.M that enables you to search in multiple lines
- `re.compile()` function: This function stores the regular expression pattern in the cache memory and is said to result in a little faster searches.
- ```python
     # without re.compile() function
     result = re.search("a+", "abc")

     # using the re.compile() function
     pattern = re.compile("a+")
     result = pattern.search("abc")
   ```
- Here function 'rectify'  and function 'spell_check'(in the video) work the same.
### 8. Regular Expressions: Anchors and Wildcard
- Anchors are used to specify the start and end of the string.
- The ‘^’ specifies the start of the string. The character followed by the ‘^’ in the pattern should be the first character of the string in order for a string to match the pattern.
- The ‘$’ specifies the end of the string. The character that precedes the ‘$’ in the pattern should be the last character in the string in order for the string to match the pattern.
- **wildcard character**: acts as a placeholder and can match any character
### 9. Regular Expressions: Characters Sets
- Character sets provide lot more flexibility than just typing a wildcard or the literal characters. Character sets can be specified with or without a quantifier. 
- a quantifier loses its special meaning when it’s present inside the character set
- **complement operator**: the caret operator can be used to match every other character other than the one mentioned inside the character set. 
-   | Pattern  | Matches                                                                                    |
    |----------|--------------------------------------------------------------------------------------------|
    | [abc]    | Matches either an a, b or c character                                                      |
    | [abcABC] | Matches either an a, A, b, B, c or C character                                             |
    | [a-z]    | Matches any characters between a and z, including a and z                                  |
    | [A-Z]    | Matches any characters between A and Z, including A and Z                                  |
    | [a-zA-Z] | Matches any characters between a and z, including a and z ignoring cases of the characters |
    | [0-9]    | Matches any character which is a number between 0 and 9                                    |
                
    | Pattern  | Equivalent to    |
    |----------|------------------|
    | \s       | [ \t\n\r\f\v]    |
    | \S       | [^ \t\n\r\f\v]   |
    | \d       | [0-9]            |
    | \D       | [^0-9]           |
    | \w       | [a-zA-Z0-9_]     |
    | \W       | [^a-zA-Z0-9_]    |
### 10. Greedy versus Non-greedy Search
- **greedy approach**: By default, a regular expression is greedy in nature. the regex greedily tries to look for the longest pattern possible in the string
- **non-greedy approach**: also called the lazy approach, where the regex stops looking for the pattern once a particular condition is satisfied
### 11. Commonly Used RE Functions
- `match()` Determine if the RE matches at the beginning of the string
- `search()` Scan through a string, looking for any location where this RE matches
- `finall()` Find all the substrings where the RE matches, and return them as a list
- `finditer()` Find all substrings where RE matches and return them as asn iterator
- `sub()` Find all substrings where the RE matches and substitute them with the given string
- `finditer()` and `findall()`: to extract all the dates, in that case you can use the finditer() function or the findall() function to extract the results.
### 12. Regular Expressions: Grouping
- **grouping**: extract sub-patterns out of a larger pattern
- Grouping is achieved using the parenthesis operators
- Grouping is a very useful technique when you want to extract substrings from an entire match
### 13. Regular Expressions: Use Cases
- Say you have a list of folders and filenames called 'items' and you want to extract (or read) only some specific files, say images ==> `".*\.jpg$"`
- trying to extract documents that start with the prefix ‘image’ and end with the extension ‘.jpg’ ==> `"image.*\.jpg$"`
- they can be used to extract features from text such as the ones listed below:
   * Extracting dates
   * Extracting emails
   * Extracting phone numbers, and other patterns.
   * checking if a new password meets the minimum criteria or not
- [Bonus excercise ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/Bonus%2Bexercise%2Bwith%2Bsolution.ipynb)
## 2. Basic Lexical Processing
### 1. Introduction
- Corpus is just a name to refer to textual data in NLP jargon.
- How to preprocess text using techniques such as
  - Tokenisation
  - Stop words removal
  - Stemming
  - Lemmatization
- How to build a spam detector using one of the following models:
  - Bag-of-words model
  - TF-IDF model
### 2. Word Frequencies and Stop Words
- word frequency distribution :  visualising the word frequencies of a given text corpus.
- **The Zipf's law** : (discovered by the linguist-statistician George Zipf) states that the frequency of a word is inversely proportional to the rank of the word, where rank 1 is given to the most frequent word, 2 to the second most frequent and so on. This is also called the **power law distribution**
- stopwords - these are the words having the highest frequencies (or lowest ranks) in the text, and are typically of limited 'importance'.
- [Working with Stop Word ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/stopwords.ipynb)
- stopwords are removed from the text for two reasons:
* They provide no useful information, especially in applications such as spam detector or search engine. Therefore, you’re going to remove stopwords from the spam dataset.
* Since the frequency of words is very high, removing stopwords results in a much smaller data as far as the size of data is concerned. Reduced size results in faster computation on text data. There’s also the advantage of less number of features to deal with if stopwords are removed.
* you’re not going to remove the rarely occurring words because they might provide useful information in spam detection
### 3. Tokenisation
- **Tokenisation** : Break the text into different words, so that each word can be used as a feature to detect whether the given message is a spam or not.
- Tokenisation - a technique that’s used to split the text into smaller elements. These elements can be characters, words, sentences, or even paragraphs depending on the application you’re working on.
- [Tokenisation ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/tokenisation_.ipynb)
- NLTK’s tokeniser which handles various complexities of text. One of them is that it handles contractions such as “can’t”, “hasn’t”, “wouldn’t”, and other contraction words and splits these up although there is no space between them.
- “o’clock” is not a contraction word
- popular tokenisers are:
   + **Word tokeniser** splits text into different words.
   + **Sentence tokeniser** splits text in different sentence.
   + **Tweet tokeniser** handles emojis and hashtags that you see in social media texts
   + **Regex tokeniser** lets you build your own custom tokeniser using regex patterns of your choice.
### 4. Bag-of-Words Representation
- **bag-of-words representation** : The central idea is that any given piece of text, i.e., tweets, articles, messages, emails etc., can be “represented” by a list of all the words that occur in it (after removing the stopwords) 
- the sequence of occurrence does not matter.
- The number of rows is equal to the number of documents
- The number of columns is equal to the vocabulary size of the text corpus.
- The value inside a cell which corresponds to a document ‘d’ and a term ‘t’ is non-zero if ‘t’ appears one or more times in 'd'.
- Each document sits on a separate row and each word of the vocabulary has a its own column. These vocabulary words are also called as **features of the text**.
- values inside any cell can be filled in two ways 
  1. you can either fill the cell with the frequency of a word (i.e. a cell can have a value of 0 or more)
  2. fill the cell with either 0, in case the word is not present or 1, in case the word is present (binary format)
- [Bag of Words ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/bag%2Bof%2Bwords.ipynb)
- Redundancy is going to increase the number of features due to which the classifier can face the _curse of dimensionality_ (error increases with the increase in number of features).
### 6. Stemming and Lemmatization
- The process of reducing the inflected forms of a word to its root form, which is also called **stemming**
- Stemming makes sure that different variations of a word, say ‘warm’, warmer’, ‘warming’ and ‘warmed,’ are represented by a single token - ‘warm’, because they all represent the same information (represented by the 'stem' of the word). 
- the stemmer will convert all the variants of ‘drive’ and ‘racing’ to those root forms only
- The process of reducing the inflected forms of a word to its dictionary form, which is also called the **‘lemma’**
- WordNet is a lexical database that can be used to lemmatise words in Python
- Computationally more expensive as compared to stemming.
- two popular stemmers:
  * **Porter stemmer**: This was developed in 1980 and works only on English words. You can find all the detailed rules of this stemmer [here](http://snowball.tartarus.org/algorithms/porter/stemmer.html).
  * **Snowball stemmer**: This is a more versatile stemmer that not only works on English words but also on words of other languages such as French, German, Italian, Finnish, Russian, and many more languages. You can learn more about this stemmer [here](http://snowball.tartarus.org/).
- Words such as ‘feet’, ‘drove’, ‘arose’, ‘bought’, etc. can’t be reduced to their correct base form using a stemmer
- A stemmer is a rule based technique, and hence, it is much faster than the lemmatizer (which searches the dictionary to look for the lemma of a word). On the other hand, a stemmer typically gives less accurate results than a lemmatizer.
- A lemmatizer is slower because of the dictionary lookup but gives better results than a stemmer. Now, as a side note, it is important to know that for a lemmatizer to perform accurately, you need to provide the part-of-speech tag. 
- [Stemming ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/AI-Machine-learning-Deep-learning-Computer-vision-NLP-Projects/blob/main/05-01_LexicalProcessing/stemming.ipynb)
- [Lemmatization ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/lemmatization.ipynb)
- With POS tag for each word, lemmatization will have more accuracy than stemming, but it will take a lot of time.
### 7. Final Bag-of-Words Representation
- [Final Bag of words ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/final%2Bbag%2Bof%2Bwords.ipynb)
- Lemmatization wont perform well if
  - POS tag of the word is not passed along with the word
  - Lemmatization only works on correctly spelt words. If there are a lot of misspelt words in the dataset, lemmatization makes no changes to them.
### 8. TF-IDF Representation
- The term TF stands for term frequency, and the term IDF stands for inverse document frequency
- TF-IDF model, takes into the account the importance of each word. In the bag-of-words model, each word is assumed to be equally important.
- the rationale behind the concept of inverse document frequency to capture word importance : If a term appears only in a select few documents, it is considered as important. The idea behind including the inverse document frequency was to get a holistic view of the word importance based on looking at the presence of the words in other documents too, rather than just looking at its presence in the current document.
- The formula to calculate TF-IDF weight of a term in a document is:
   $$tf_{t,d} = \frac{frequency of term 't' in document 'd'}{total terms in document 'd'}$$
   $$idf_{t} = log \frac{total number of documents}{total documents that have term 't'}$$
   $$tf - idf = tf_{t,d} * idf_{t} $$
- For a given set of documents, the idf score of a term is same across all the documents. 
- In the **tf score** representation, some people use only the frequency of the term, i.e. they don’t divide the frequency of the term with the total number of terms
- In the **idf score** representation, some people use natural log instead of the log with base 10
- [TF IDF ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/tf_idf.ipynb)
### 9. Building a Spam Detector-I
- [Spam Detector ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/Spam%2BDetector.ipynb)
- Words less than a certain threshold are removed to eliminate special characters such as double exclamation marks, or double dots (the period character). And you won’t lose any information by doing this because there are no words less than two characters other than some stopwords (such as ‘am’, ‘is’, etc.).
### 10. Building a Spam Detector-II
- Naive Bayes assumes independence between features. Now, in text classification such as spam detection, only the presence of certain words matter. It doesn't matter if they occur before or after certain words. Hence, Naive Bayes often performs very well on these problems.
-  ‘binary’ parameter to ‘True’ in the CountVectorizer() function : ‘1’ means the word, ‘0’ means the absence of that word in that document.
-  pickle library can be used to save the model on the disk.
- Improve spam detector
  * Look for the phone numbers in the message
  * Look for the capitalized words at the start of the message.
  * Look for multiple special characters such as exclamation marks.
### 11. Summary
## 3. Advanced Lexical Processing
### 1. Introduction
### 2. Canonicalisation
- **canonicalisation** means to reduce a word to its base form. Stemming and lemmatization were just specific instances of it. Stemming tries to reduce a word to its root form. Lemmatization tries to reduce a word to its lemma. The root and the lemma are nothing but the base forms of the inflected words.
-   | British Spelling  | Americal Spelling |
    |----------|--------------|
    | Colour   | Color |
    | Theatre   | Theatre |
    | Defence   | Defense |
    | Travelling   | Traveling |
    | Tokenise   | Tokenize |
- working on a text corpus which contains misspelt words ( Ex: ‘disappearing’ - ‘dissappearng’  and ’disapearing’)
  * Stemming gives -  ‘dissappear’ and ‘disapear’ ( Still have redundant tokens)
  * lemmatization won’t even work on these two words and will return the same words if it is applied because it only works on correct dictionary spelling
- **edit distance** which can then be used to build a spell corrector to rectify the spelling errors in the text
- **phonetic hashing** which will help you canonicalise different versions of the same word to a base word.
### 3. Phonetic Hashing
- **phonetic hashing** : reduce all the variations of a particular word to a common word
1. Phonetic having is used to canonicalise words that have different variants but the same phonetic characteristics, i.e. the same pronunciation. 
2. Each word is assigned. A hash code based on its phoneme
3. The phoneme is the smallest unit of sound
4. Soundexes are algorithms that can be used to calculate the hash code of a given word. The algorithms differ from language to language. 
- just by looking at the pattern of the consonants, we get the pronunciation class
- Algorithm (For a given word, apply the following steps):
  1. Retain the first letter of the word as is
    1. Soundex is based on the rationale that English pronunciation depends on the first letter and pattern of consonants
        1. Example: Words such as ‘flower’,’aprln’,’brdg’ are still interpretable
  2. Replace consonants with digits according to the following
    1. b,f,p,v -> 1
    2. c, g, j, k, q, s, x, z => 2
    3. d, t => 3
    4. m, n => 5
    5. r => 6
    6. h, w, y => unencoded
  3. Remove all vowels
  4. Continue till the code has one letter and three numbers. If the length of Code is greater than four, then truncate it to four letters. In case the code is shorter than four letters, pad it with zeroes. 
- [Soundex ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/soundex.ipynb)
- Arriving at the Sounds of ‘Chennai’
  1. ‘C’ becomes the first letter
  2. After encoding, the code becomes CE55AI
  3. After removing the vowels and merging 55 into a single 5, the code becomes C5
  4. The code is shorter than four letters, so it is padded with zeros to get the final code C500
- American Soundex is the most popular Soundex algorithm. It buckets British and American spellings of a word to a common code.
- It doesn't matter which language the input word comes from - as long as the words sound similar, they will get the same hash code.
- Arriving at the Sounds of ‘Mississippi’
  1. After mapping the consonants, the code becomes MI22I22I11I.
  2. remove all the vowels => M21
  3. Pad/Truncate to make it 4 characters => M210
- The vowels and the letters ‘H’, ‘Y’ and ‘W’ are the letters whose sounds change in a word in different accents and pronunciations.
- Words with different pronunciations tend to have same consonant sounds but different vowels and ‘H’, ‘Y’ and ‘W’ sounds. Hence, they are not the identity of the words. The consonants are the real identity of the words except for the consonants ‘H’, ‘Y’ and ‘W’.
- | city names | Soundex codes  |
  | ------ | --------|  
  |Banglore | B524 |
  |Bengaluru | B524 |
  |Bagalkota | B242 |
  |Bombay | B510 |
  |Bambai | B510 |
  |Mumbai | M510 |
  |Mysuru | M260 |
  | Chandigarh|C532|
### 4. Edit Distance
- An edit distance is a distance between two strings which is a non-negative integer number. The minimum number of edits required to convert a string into another.
- An edit operation can be one of the following:
  + **Insertion** of a letter in the source string. To convert ‘color’ to ‘colour’, you need to insert the letter ‘u’ in the source string.
  + **Deletion** of a letter from the source string. To convert ‘Matt’ to ‘Mat’, you need to delete one of the ‘t’s from the source string.
  + **Substitution** of a letter in the source string. To convert ‘Iran’ to ‘Iraq’, you need to substitute ‘n’ with ‘q’
- ![Imgur](https://i.imgur.com/pFHDayq.png)
- [Edit Distance ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/edit%2Bdistance.ipynb)
- The Damerau–Levenshtein distance, apart from allowing the three edit operations, also allows the swap (transposition) operation between two adjacent characters which costs only one edit instead of two
### 5. Spell Corrector - I
- Spell Corrector Techniques
  * very basic and elementary which use lexical processing
  * state-of-the-art performers which use deep learning architectures
- Norvig’s spell corrector which gives you really good performance and result
- [Spell corrector ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-01_LexicalProcessing/spell_corrector.ipynb)
- function `words()` : tokenises any document that’s passed to it
- ‘Counter’ class : creates a frequency distribution of the words present in the seed document. Each word is stored along with its count in a Python dictionary format You could also use the NLTK’s `FreqDist()`
- A seed document acts like a lookup dictionary for a spell corrector since it contains the correct spellings of each word. 
- a seed document not only contains all the correct words but it could also be used to create a frequency distribution of all these words. This frequency will be taken into consideration when there are more than one possibly correct words for a given misspelled word.
- The `edits_one()` function creates all the possible words that are one edit distance away from the input word. Most of the words that this function creates are garbage
-  `edits_two()` function creates a list of all the possible words that are two edits away from the input word. Most of these words will also be garbage
- The `known()` function filters out the valid English word from a list of given words. It uses the frequency distribution as a dictionary that was created using the seed document. If the words created using edits_one() and edits_two() are not in the dictionary, they’re discarded.
- `possible_corrections()` returns a list of all the potential words that can be the correct alternative spelling.
   1. It first checks if the word is correct or not, i.e. if the word typed by the user is a present in the dictionary or not. If the word is present, it returns no spelling suggestions since it is already a correct dictionary word.
   2. If the user types a word which is not a dictionary word, then it creates a list of all the known words that are one edit distance away. If there are no valid words in the list created by edits_one() only then this function fetches a list of all known words that are two edits away from the input word
   3. If there are no known words that are two edits away, then the function returns the  original input word. This means that there are no alternatives that the spell corrector could find. Hence, it simply returns the original word.
- `prob()`:  The function returns the probability of an input word. This is exactly why you need a seed document instead of a dictionary.
- The possible_corrections() function will return all these words. But the prob() function will create a probability associated with each of these suggestions and return the one with highest probability.

### 6. Spell Corrector - II
```python
   from spell_corrector import rectify
   correct = rectify("laern")
   print(correct)
```
- Here function 'rectify'  and function 'spell_check'(in the video) work the same.
### 7. Pointwise Mutual Information - I
- **pointwise mutual information** (PMI): If the PMI score is more than a certain threshold then you can choose to replace these terms with a single term such as ‘International_Institute_of_Information_Technology_Bangalore’.
- Advanced Tokenisation: 
  1. Involves identifying separate terms and representing them as a single token.
  2. Terms such as ‘New York’, ‘Indian Institute of Technology’ should be represented as single entity.
- $$PMI(x, y) = log ( P(x, y)/P(x)P(y) )$$
- For terms with three words, the formula becomes:
 $$PMI(z, y, x) = log [(P(z,y,x))/(P(z)P(y)P(x))]$$
 $$= log [(P(z|y, x)*P(y|x))*P(x)/(P(z)P(y)P(x))]$$
 $$= log [(P(z|y, x)*P(y|x))/([P(z)P(y))] $$
- The window to look at to calculate the probability of a word or phrase is called the occurrence context
- Various choices for occurrence contexts:
  1. Entire document
  2. Paragraph
  3. Sentence
  4. Word
### 8. Pointwise Mutual Information - II
- n-grams: N-Grams: A sequence of ’n’ consecutive words from an input stream
  - Example: “To be or not to be”
  - Bigram(2-gram) of above string
    - (“To be”, “be or”,”or not”,”not to”,”to be”)
- calculating PMI for terms whose length is more than two is still very costly for any relatively large corpus of text
- After calculating the PMI score, you can compare it with a cutoff value and see if PMI is larger or smaller than the cutoff value.
- A good cutoff value is zero. Terms with PMI larger than zero are valid terms, i.e. they don’t need to be tokenised into different words
  - For example, the term ‘New Delhi’ has a PMI greater than zero. It can be replaced with ‘New_Delhi’. This way, it won’t be tokenised while using the NLTK tokeniser.
- Terms that have PMI higher than zero can be replaced by a single term by simply attaching the multiple words using an underscore.
### 9. Summary
# 2. Syntactic Processing
## 1. Introduction to Syntactic Processing & PoS Tagging
### 1. Introduction
### 2. Syntax and Syntactic Processing
- arrangement of words in a sentence plays a crucial role in better understanding the meaning of the sentence. These arrangements are governed by a set of rules that we refer to as ‘syntax’, and the process by which a machine understands the syntax is referred to as syntactic processing
- Syntax: A set of rules that govern the arrangement of words and phrases to form a meaningful and well-formed sentence
- Syntactic processing: A subset of NLP that deals with the syntax of the language.
- Syntactic analysis checks the grammatical structure of a sentence. Semantic analysis deals with the meaning of a sentence.
- Syntactic Processing forms the backbone of various NLP applications where it is cubical to understand the meaning and structure of language.
- Lexical analysis is the data pre-processing and feature extraction step. It involves analysis at word level. Syntactical analysis aims at finding structural relationships among the words of a sentence.
- lexical processing does **not** look
  - Word order and meaning. 
    - Syntactic analysis aims to find how words are dependent on each other. Changing the word order will make it difficult to comprehend a sentence.
  - Incorporating stop words to analyse the grammatical structure of sentences
    - Removing stop words can altogether change the meaning of a sentence; hence, syntactic processing analyses the grammatical structure of     a sentence by incorporating stop words.
  - Identifying the parts-of-speech words in a sentence
    - Identifying the correct part of speech of a word is important. Example:'cuts and bruises on his face' (Here, 'cuts' is a noun.) 'he cuts an apple' (Here, 'cuts' is a verb.)
### 3. Parts of Speech
- A word can be tagged as a noun, verb, adjective, adverb, preposition, etc., depending upon its role in the sentence. These tags are called the PoS tags. 
- Assigning the correct tag, such as noun, verb and adjective, is one of the most fundamental tasks in syntactic analysis.
- Parts of speech (PoS) are the groups or classes of words that have similar grammatical properties and play similar roles in a sentence. - - PoS are defined based on how they relate to the neighbouring words.
- A PoS tag can be classified in two ways: open class and closed class.
- Open class refers to tags that are evolving over time and where new words are being added for the PoS tag.
  - Noun
  - Verb
  - Adjective
  - Adverb
  - Interjection
- Closed class refers to tags that are fixed and do not change with time.
  - Prepositions
  - Pronouns
  - Conjunctions
  - Articles
  - Determiners
  - Numerals
- Examples
  - Open Class
    - Name of the person
    - Words that can be added or taken from another language such as 'Yoga','Karma'
    - Words that are nouns but can be used as verbs such as ‘Google’
    - Words that are formed by a combination of two words such as football, full moon and washing machine
    - A [proper noun](https://universaldependencies.org/docs/u/pos/https://universaldependencies.org/docs/u/pos/) is a noun (or nominal content word) that is the name (or part of the name) of a specific individual, place or object and is covered under open class.
    - [Adverbs ](https://universaldependencies.org/docs/u/pos/)are words that typically modify verbs for categories such as time, place, direction or manner. They may also modify adjectives and other adverbs.
    - An [interjection ](https://universaldependencies.org/docs/u/pos/)is a word that is used most often as an exclamation or part of an exclamation. It typically expresses an emotional reaction, is not syntactically related to other accompanying expressions and may include a combination of sounds not otherwise found in the language. It is covered under open class.
  - Closed Class
    - Articles: a, an, the 
    - Pronouns: you and I 
- [spaCy ](https://spacy.io/)is an open-source library used for advanced natural language processing
- alphabetical list of 36 part-of-speech tags used in the [Penn Treebank Project](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html)
### 4. PoS Tagging
- ![Imgur](https://i.imgur.com/EBQczag.png)
- How to Build a PoS Tager ?
  1. Given a set of training documents, prepare a list of all the PoS tags assigned to a word and their respective frequencies. 
  2. Sentence S1={ W4, W1,W3,}
  3. Predictions: W_4 -> Noun, W1 -> Adjective, W3 -> Pronoun
- ![Imgur](https://i.imgur.com/WFYtkUw.png)
  - In this table, the word ‘Word_1’ occurs as a noun two times, and as an adjective, it occurs six times and so on in the training dataset
  - In this approach, we miss the context and same PoS tagging is applied all the time
- simple frequency-based PoS tagger, you cannot distinguish its PoS tags in different situations.
- two types of PoS taggers
  - **Rule-based tagger**: Here, you assign the most frequent PoS tags that appear in the training data to the test data set. However, sometimes, it does not give satisfactory results because it does not incorporate the context of the word.
  - **Sequential tagger (Hidden Markov Model)**: Sequence labelling is the task of assigning respective PoS tags of words in a sentence using the PoS tag of the previous word in that sentence.
### 5. Hidden Markov Model - I
- Sequence labelling is the task of assigning the respective PoS tags of the words in the sentence using the PoS tag of the previous word in the sentence.
- Hidden Markov Model can be used to do sequence labelling, which means that it takes input of words in a sequence and assigns the PoS tags to each word based on the PoS tag of the previous word. 
- Hidden Markov Model:
  - When you observe (read/listen) a sentence, you only observe the words in the sentence and not their PoS tags; thus, PoS tags are hidden.
  - You must infer these hidden tags from your observations, and that's why Hidden Markov Model is called Hidden.
- two assumptions that HMM
  - The PoS tag of the next word is dependent only on the PoS tag of the current word.
  - The probability of the next word depends on the PoS tag of the next word. 
- **Emission matrix**: This matrix contains all words of the corpus as row labels; the PoS tag is a column header, and the values are the conditional probability values.
- **Transition matrix**: This matrix contains PoS tags in the column and row headers. .
### 6. Hidden Markov Model - II
- There are many combinations of PoS tags possible for the sentence ‘S’ such as NVN, NNN, VVV and VVN or NNV.
- Score of NNN for Sentence "Sumit teaches NLP":
  - [P(Start-Noun)*P(Sumit|Noun)]*[P(Noun-Noun)*P(teaches|Noun)]*[P(Noun-Noun)*P(NLP|Noun)]
-  generalised expression of n terms and t tags -  t^n
### 7. PoS Tagging Application Part - I
- PoS tag in a given sentence and completed two use cases:
  - Heteronyms use case
  - Feature extraction case study
- **Heteronyms** are words that have the same spelling but mean differently when pronounced differently.
- [Heteronyms ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/Heteronyms_POS.ipynb)
### 8. PoS Tagging Application Part - II
- PoS tagging using spaCy
```python
   model = spacy.load(“en_core_web_sm”)
```
- ‘**en**’ stands for English language, which means you are working specifically on English language using the spaCy library.
- ‘**core**’ stands for core NLP tasks such as lemmatization or PoS tagging, which means you are loading the pre-built models which can perform some of the core NLP-related tasks.
- ‘**web**’ is the pre-built model of the spaCy library which you will use for NLP tasks that are trained from web source content such as blogs, social media and comments.
- ‘**sm**’ means small models which are faster and use smaller pipelines but are comparatively less accurate. As a complement to ‘sm’, you can use ‘**lg**’ or ‘**md**’ for larger pipelines which will be more accurate than ‘sm’.
```python
   #Use the model to process the input sentence
   tokens = model("She wished she could desert him in the desert.")
   # Print the tokens and their respective PoS tags.
   for token in tokens:
      print(token.text, "--", token.pos_, "--", token.tag_)
```
- ‘token.pos_’, it prints the part of speech and using ‘token.tag_’, it prints the PoS tags corresponding to each token in a given sentence.(provided by the Penn treebank)
- **Word sense disambiguation (WSD)**: WSD is an open problem in computational linguistics concerned with which sense of word is used in a sentence. When the system is not able to identify its correct pronunciation for the words which have the same PoS tag but different meanings in different contexts
- PoS tagging works pretty accurately to detect heteronyms but fails to distinguish between the words having the same spelling and the same PoS tags
- WSD is altogether a broader area to discover and it is an open problem in computational linguistics concerned with identifying which sense of a word is used in a sentence.
- Live 
  - he word ‘live’ can have a VERB PoS tag and sometimes it may have an ADJECTIVE PoS tag. Consider the following two examples:
    - We can see live (adjective) animals.
    - I live (verb) in India.
- Minute 
  - The word ‘minute’ can act as an adjective (which means small, the pronunciation is ‘mainute’) or it can act as a noun (a unit of time, the pronunciation is ‘minut’). Consider the following two examples: 
    - There is a minute (adjective) difference in crimson red and red colours.
    - The minute (noun) hand of the clock is broken down.
- Wind
  - The word ‘wind’ can act as a noun (related to air movement, the pronunciation is ‘wind’) or it can act as a verb (related to tightening the spring, the pronunciation is ‘waind’). Consider the following two examples:
    - We have experienced a heavy wind (noun) in the afternoon.
    - Please wind (verb) up the rope on the terrace.
### 9. PoS Tagging Case Study Part - I
- What will be the correct order of steps before extracting the noun PoS tags from the data set.
  - Calculate the PoS tags of each token and then convert them into their lemma form so that each word comes into their root form. Now, once you find the lemma form of each token, count the frequency of each word which has a noun PoS tag.
### 10. PoS Tagging Case Study Part - II
- ```python
   # shorten the pipeline loading
   nlp=spacy.load('en_core_web_sm',disable=['parser','ner'])
  ```
- The most frequently used lemmatized forms of nouns inform us about the product features people are talking about in product reviews.
- In order to process the review data faster, Spacy allows us to use the idea of enabling parts of the model inference pipeline via the spacy.loads() command and the disable parameter.
- [Case Study using Samsung Data ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/POS2_ipynb_txt.ipynb)
- [Case Study data after Removing stop words ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/POS4_ipynb_txt.ipynb)
### 11. Summary
[Syntactic Processing ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/SyntacticProcessing_Summary.ipynb)
## 2. Parsing
### 1. Introduction
### 2. Constituency Parsing
- Constituency parsing is the process of identifying the constituents in a sentence and the relation between them. This helps understand the syntactic nature of the sentence and its meaning.
- ![Imgur](https://i.imgur.com/BFkeI8B.png)
- a constituent parse tree can be divided into three levels 
  - Sentence constituent:
    - S (upGrad is a great platform)
    - NP: Noun phrase (upGrad) 
    - VP: Verb phrase (is a great platform) 
  - Sentence words:  ‘upGrad’, ‘is’, ‘a’, ‘great’, ‘platform’
  - Part-of-speech tags: NNP, VBZ, NP, DT, JJ, NN 
- A constituency parse tree always contains the words of a sentence as its terminal nodes. Usually, each word has a parent node containing its part-of-speech tag (noun, adjective, verb, etc.).
- All the other non-terminal nodes represent the constituents of the sentence and are usually one of verb phrases, noun phrases or prepositional phrases (PP)
- a sentence can be created with the concatenation of a noun phrase and a verb phrase
- the noun phrase is divided into a determiner, adjective and noun
- constituency parsing creates trees containing a syntactical representation of a sentence according to a context-free grammar rule. This representation is highly hierarchical and divides the sentences into its single phrasal constituent.
- constituency parsing has been used in word processing software, grammar checking software, question answering system, etc..
- To understand ambiguity with a parse tree, let’s consider this sentence : “Look at the man with one eye.” 
  - This sentence may have the following two meanings: 
     - Look at the man using only one of his eyes.
     - Look at the man who has one eye.
- if we are able to identify the relationship among the words instead of looking at individual constituents or PoS tags, then understanding each word with other words will be easier, and the machine will be able to understand the syntax or meaning of the sentence better. This relationship structure can be drawn using the **dependency parsing technique**
- ![Imgur](https://i.imgur.com/IN2yfyc.png)
### 3. Dependency Parsing
- Dependency parsing identifies the relation between words and produces a concise representation of these dependencies. 
- Dependency parsing, as the name suggests, aims at uncovering the dependencies between individual lexical items(words) and does not depend on the order of these items.
- Unlike Constituency parsing, Dependency parsing does not describe the overall structure of the sentence
- It only identify relations(dependencies) between individual words in a sentence and produces a concise representation of these dependencies.  
- Each word is a node in parse tree
- There exactly one node with no incoming arc(root)
- Each non-root has exactly one incoming arc
- There is a unique path from root node to each non-root node
- the universal dependency tags [here ](https://universaldependencies.org/docs/en/dep/)that spaCy uses
- ![Imgur](https://i.imgur.com/xbqPuvn.png)
  - the role of each word one by one
    - The word 'had' is the root. 
    - The phrase ‘Economic news’ is the nominal subject (nsubj).
    - The phrase 'little effect' is the direct object (dobj) of the verb 'had'
    - The word 'on' is a preposition associated with 'little effect'.
    - The noun phrase 'financial markets' is the object of 'on'.
  - the role of each word in the parse
    - The word 'Economic' is the modifier of ‘news’. 
       + news -> amod -> economic)
    - The words ‘financial’ and ‘little’ modify the words 'markets' and 'effect', respectively.
       + effect -> amod -> little
       + markets -> amod -> financial
    - The two words ‘on’ and ‘markets’ have no incoming arcs. The word ‘on’ is dependent on the word ‘effect’ as a nominal modifier.
       + effect -> prep -> on
    - The word ‘markets’ is an object of the word ‘on’.
       + on -> pobj -> markets
- [visualise the dependency parse of this sentence here.](https://explosion.ai/demos/displacy?text=Economic%20news%20had%20little%20effect%20on%20financial%20markets&model=en_core_web_sm&cpu=0&cph=0)
### 4. Parsing - Python Demonstration Part - I
- it is always recommended to avoid using passive sentences in your text, document or email. So, here, you are going to design an application to identify whether a particular sentence is in active or passive voice. 
- ‘displacy’ library which is a modern syntactic dependency visualiser.
- When you build the dependency parse tree of all the passive sentences, there is a presence of ‘nsubjpass’ dependency relation most of the time
- the number of arrows emitting from a particular word of a sentence in the dependency parse tree are called the ‘children’ of that word
- The root word in any dependency parse tree does not have any parent. It will however have children.
- [Parsing - Python Demonstration Part - I ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/Dep_parsing1_ipynb_txt.ipynb)
### 5. Parsing - Python Demonstration Part - II
- [Parsing - Python Demonstration Part - II ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/Dep_parsing2_ipynb_txt.ipynb)
### 6. Parsing - Python Demonstration Part - III
- [Parsing - Python Demonstration Part - III ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/Dep_parsing3_ipynb_txt.ipynb)
### 7. Summary
## 3. NER and CRF
### 1. Introduction
### 2. Named Entity Recognition
- NER techniques are applied in various fields such as search engine, chatbot and mainly in entity extraction in the long texts such as reviews, books, blogs and comments
- Named Entity Recognition (NER) enables you to easily identify the key elements in a piece of text, such as a person’s name, locations, brands, monetary values, dates and so on. 
- Most off-the-shelf tools for NER are shipped with pre-trained models and pre-defined named Entity types that they can recognise. But that may not always be sufficient for our applications
- Some commonly used entity types are as follows:
  + **PER**: Name of a person (John, James, Sachin Tendulkar)
  + **GPE**: Geopolitical entity (Europe, India, China)
  + **ORG**: Organisation (WHO, upGrad, Google)
  + **LOC**: Location (River, forest, country name)
  + **Date** is an entity type of entities such as ‘18 Jan’ and ‘first quarter’.
### 3. Name Entity Recognition How to ?
- Most of the named entities are names of people (Mother Teresa), places (California, New York), organisations (American Express, Deutsche Bank), etc.
- **Noun PoS tags**: Most entities are noun PoS tags. However, extracting noun PoS tags is not enough because in some cases, this technique provides ambiguous results. 
- Simple rule-based NER tagger: This is another approach to building an NER system. It involves defining simple rules such as identification of faculty entities by searching ‘PhD’ in the prefix of a person's name.
- However, such rules are not complete by themselves because they only work on selected use cases. There will always be some ambiguity in such rules. 
- Simple rules to identify named entities:
  - Depending on the application, simple rule-based methods can work. 
    - Example: Creating a list of faculty members holding a PhD at all IITs
    - Simple Rule: a faculty with PhD will have Dr or Doctor before its name.
- Works only for very simple cases:
  - May not always be possible to come up with unambiguous rules.  
- Use Machine Learning to recognise Named Entities
- [NER Commented ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/NER_Commented.ipynb)
### 4. IOB Labelling
- IOB (inside-outside-beginning) labelling is one of many popular formats in which the training data for creating a custom NER is stored. IOB labels are manually generated.
- The IOB format tags each token in the sentence with one of the following three labels: I - inside (the entity), O - outside (the entity) and B - at the beginning (of entity). IOB labelling can be especially helpful when the entities contain multiple words. 
- Consider the following example for IOB labelling:
- Sentence: ‘Donald Trump visit New Delhi on February 25, 2020 ”
  | Donald | Trump | visit | New | Delhi | on | February | 25 | , | 2020 |
  |-- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
  |B-Person | I-Person | O | B-GPE | I-GPE | O | B-Date | I-Date | I-Date | I-Date|
- Some applications use labelling method instead of IOB format
- S: ‘In[O] the[O] initial[O] stage[O], Cancer[D] can[O] be[O] treated[O] using[O] Chemotherapy[T]’
### 5. NER: Python Demonstration
- [NER: Python Demonstration ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/Dep_parsing3_ipynb_txt.ipynb)
  ```python
  import spacy # import spacy module
  model = spacy.load("en_core_web_sm") #load pre-trained model
  doc = "Any sentence"
 
  processed_doc = model(doc); #process input and perform NLP tasks
  for ent in processed_doc.ents:
     print(ent.text, " -- ", ent.start_char, " -- ", ent.end_char, " -- ", ent.label_)
  ```
- we can use NER techniques to automatically identify PERSONS in the text and remove PERSON names from the text
### 6. ConditionalRandom Field: Overview
- you can not perform Named Entity Recognition using a predefined model in Spacy all the time because you may get the wrong result
- sequence labelling can be used to perform Name Entity Recognition tasks
- Conditional Random Fields are the class of probabilistic models. There are two terms in the CRF nomenclature that you need to keep in mind, which are as follows:
  + **Random fields**: These indicate that the CRF is probability a distribution-based machine learning model.
  + **Conditional**: This indicates that the probabilities are conditional probabilities.
- ![Imgur](https://i.imgur.com/4ZXkvpQ.png)
- $$f_{1}(X,x_{i},x_{i-1},i)=1  (if x_{i} = Xx+) $$ 
- $$f_{1}(X,x_{i},x_{i-1},i)=0 $$ (word starting with capital letter)
- $F_{1}$ - Feature function with 4 inputs
- i  - position / location of word in sentence
- X - complete input sequence
- $xi$ = word at a given position I
- $x_{i-1}$ = word at a position I-1
### 7. CRF: Model Training Part-I
- Apart from the training data set, you require features and their values to train a machine learning model. Here, the training corpus is nothing but the text data. You need to create features out of this text data, which you can feed into the model.
- Some commonly used features in the CRF technique for NER applications are as follows:
  - You can build logic on the input word $x_{i}$ and on the surrounding words, which could be $x_{i-1}$ or $x_{i+1}$.
  - The PoS tag of the word $x_{i}$ and surrounding words.
  - Is a particular word present in a dictionary (dictionary of common names, dictionary of organic chemicals, etc.)
  - Word shapes:
    - 26-03-2021 => dd-dd-dddd
    - 26 Mar 2021 => dd Xxx dddd
    - W.H.O => X.X.X
    - Presence of prefix and suffixes 
### 8. CRF: Model Training Part-II
- three feature functions
  - $f1 (X, x_{i}, x_{i-1}, i) = 1$ if $x_{i}= Xx+;$ otherwise, 0 (Words starting with an uppercase letter)
  - $f2 (X, x_{i}, x_{i-1}, i) = 1$ if $x_{i}= Noun$ and $x_{i-1}$ is Noun; otherwise, 0 (Continuous entity)
  - $f3 (X, x_{i}, x_{i-1}, i) = 1$ if $x_{i} = Inc$ and $x_{i-1} = B-Org;$ otherwise, 0 (Company names often end with Inc.)
- the definition of the feature functions as follows:
  - The f1 feature indicates that if a particular word in the given sentence starts with an uppercase letter, then assign 1 as the value of f1; otherwise, assign 0 as the value of f1 to this word. 
  - The f2 feature indicates that if a particular word in the given sentence has a PoS tag of noun and the word before it also has a PoS tag of noun, then assign 1 as the value of f2 as to this word; otherwise, assign 0 as the value of f2 to this word.
  - The f3 feature indicates that if a particular word in the given sentence is ‘Inc’ and the word before it has the NER tag of B-ORG, then assign 1 the value of f3 to this word; otherwise, assign 0 as the value of f3 to this word.
- the model considers all the possible combinations of IOB tags of the given training example and calculates the scores of each combination using the weights corresponding to each feature function. The model starts the computation by taking any random initial weights for each feature function and iteratively modifies the weights until it reaches a stage where the score of the correct IOB tag sequence is the highest.
### 9. CRF: Model Training Part-III
### 10. CRF: Model Prediction
- The CRF model generates weights iteratively for each feature function such that the correct sequence of NER tags of the training corpus obtains the highest score.
- When you predict the NER tags for a given test sequence, it provides the output of NER tags with the highest score after calculating it using the already trained weights.
- If the model calculates the highest score for a different incorrect combination of NER sequence, then it will predict that incorrect sequence as the output, and the model will throw an error.
### 11. Custom NER: Python Implementation Part-I
- [CRF ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-02_SyntacticProcessing/CRF.ipynb)
- to perform the CRF model building task, below packages will be used
   - pycrf
   - sklearn-crfsuite
```python
#Define a function to get the above defined features for a word.
	def getFeaturesForOneWord(sentence, pos):
	  word = sentence[pos]
	 
	  features = [
	    'word.lower=' + word.lower(), # serves as word id
	    'word[-3:]=' + word[-3:],     # last three characters
	    'word[-2:]=' + word[-2:],     # last two characters
	    'word.isupper=%s' % word.isupper(),  # is the word in all uppercase
	    'word.isdigit=%s' % word.isdigit(),  # is the word a number
	    'words.startsWithCapital=%s' % word[0].isupper() # is the word starting with a capital letter
	  ]
	 
	  if(pos > 0):
	    prev_word = sentence[pos-1]
	    features.extend([
	    'prev_word.lower=' + prev_word.lower(), 
	    'prev_word.isupper=%s' % prev_word.isupper(),
	    'prev_word.isdigit=%s' % prev_word.isdigit(),
	    'prev_words.startsWithCapital=%s' % prev_word[0].isupper()
	  ])
	  else:
	    features.append('BEG') # feature to track begin of sentence 
	 
	  if(pos == len(sentence)-1):
	    features.append('END') # feature to track end of sentence
	 
	  return features
```
- This function is divided into the following two parts:
  - Getting the information of the current word
  - Getting the information of the previous word
- function ‘**getFeaturesForOneWord(sentence, pos)**’, you are defining the features to get the information on the current word.
- six feature functions, which are as follows:
  - Feature-1 (‘word.lower’): This functionality is converting the current word into lowercase and giving the value of feature as a lowercase word.
  - Feature-2 (‘word[-3:]’): This feature is getting the last three characters of the current word. The purpose of defining this feature is to check whether a word contains ‘ing’ or ‘ed’ or any other characters at the end so that the model can check if it is a verb or not.
  - Feature-3 (‘word[-2:]’): This feature is getting the last two characters of the current word. The purpose of defining this feature is to check whether a word contains ‘ing’, ‘ed’ or any other characters at the end so that the model can check if it is a verb or not.
  - Feature-4 (‘word.isupper’): This feature will return True if the word is in uppercase; otherwise, it will return False.
  - Feature-5 (‘word.isdigit’): This feature will return True if the word is a digit; otherwise, it will return False.
  - Feature-6 (‘words.StartsWithCapital’): This feature will return True if the word starts with an uppercase character; otherwise, it will return False.
  - Feature-7 (‘prev_word.lower’): This function converts the previous word into lowercase and gives the value of feature as a lowercase word.
  - Feature-8 (‘prev_word.isupper’): This feature will return True if the previous word is in uppercase; otherwise, it will return False.
  - Feature-9 (‘prev_word.isdigit’): This feature will return True if the previous word is a digit; otherwise, it will return False.
  - Feature-10 (‘prev_words.StartsWithCapital’): This feature will return True if the previous word starts with an uppercase character; otherwise, it will return False.
  - Feature-11 (‘BEG’): This feature will return ‘BEG’ if the word is the first word of the sentence.
  - Feature-12 (‘END’): This feature will return ‘END’ if the word is the last word of the sentence.
- The input variable (X) is computed using the function ‘getFeaturesForOneSentence’, and the output variable (Y) is computed using the ‘getLabelsInListForOneSentence’ function.
### 12. Custom NER: Python Implementation Part-II
- fit the model using ‘X_train’ and ‘Y_train with a iteration limit as 100
```python
	# Build the CRF model.
	crf = sklearn_crfsuite.CRF(max_iterations=100)
	crf.fit(X_train, Y_train)
```
### 13. Summary
- What is syntactic processing?
  - It is a technique of analysing sentences to determine the grammatical structure of a sentence. By conducting syntactic analysis, a machine can analyse and understand the function of words arranged in a sentence. It employs grammar rules to find the structure of sentences.
- What is PoS Tagging?
  - Parts-of-speech (POS) tagging is used to assign tags to words such as nouns,adjectives and verbs. The software uses POS tagging to first read the text and then differentiate the words by tagging. The software uses algorithms such as rule-based tagging, sequential probability techniques such as the Hidden Markov Model (HMM) and deep learning methods for parts-of-speech tagging.
- Explain Dependency Parsing in NLP.
  - Dependency parsing is a process of assigning a syntactic structure to a sentence and identifying its dependency parse tags. This process is crucial to understand the relations among words in a sentence.
- What is NER?
 - Named entity recognition (NER) is also referred to as entity chunking or entity identification. It is the task of identifying and categorising the key information that includes entities such as a person, a location, a date or an event in the text. An entity can be any word or a series of words that consistently refers to the same thing.
- Where can NER be used?
  - Classifying content for news providers
  - Automatically summarising resumes using keywords
  - Search engine algorithms such as Google Search
  - Empowering recommendation systems
  - Classifying treatment and diseases in biomedical data sets
- What are some popular Python libraries that are used for NLP?
  - Spacy
  - NLTK
- What are the real-life examples of syntactic processing?
  - Product features categorisation using customer reviews
  - Name Entity Recognition (NER) in question answering systems
  - NER identification of diseases and treatment in healthcare
  - Grammar check of the document
  - Heteronym detection
- What are the applications of dependency parsing?
  - Grammar checking
  - Active and passive voice identification and document quality check
- What is parsing?
  - Syntactic analysis or parsing may be defined as the process of analysing the strings of symbols in natural language conforming to the rules of formal grammar.
  - The origin of the word ‘parsing’ is from the Latin word ‘pars’, which means ‘part’.
# 3. Semantic Processing I
## 1. Knowledge Graph
### 1. Introduction to Semantic Processing
- Semantic processing is probably the most challenging area in the field of NLP partly because the concept of 'meaning' itself is quite wide and because it is difficult to make machines understand the text the same way as we do–inferring the intent of a statement, the meanings of ambiguous words, dealing with synonyms, detecting sarcasm, etc.
### 2. Knowledge Graphs
- In the case of semantic processing, the text data is aggregated on the graph-based data structure. In the knowledge graph, entities are represented by nodes, where some pairs of the entities are related in some sense. These relations are represented by edges.
- A 'graph' is a structure that contains a set of objects (repreented by nodes), where some paris of objects are related (via edges) in some sense.
- Graphs as Semantic Database: Nodes represent entities, and edges contains semantic relation between them
- ![Imgur](https://i.imgur.com/j2Hzwfk.png)
- The different types of knowledge graphs are as follows:
  - [WordNet:](https://wordnet.princeton.edu/) This is a lexical database of semantic relations between words. It is developed by Princeton University.
  - [ConceptNet](https://conceptnet.io/): This is a freely available semantic network that is designed to help computers understand the meanings of words that people use. It is developed by MIT.
  - Unified Medical Language System (UMLS): It is a set of files and software that brings together many health and biomedical vocabularies and standards to enable interoperability between computer systems.
  - Google Search
- ![Imgur](https://i.imgur.com/ZQgnhoy.png)
- Many companies create their own knowledge graphs according to their company requirements.
  - Microsoft uses knowledge graphs for the Bing search engine, LinkedIn data and academics.
  - Facebook develops connections between people, events and ideas, focusing mainly on news, people and events related to the social network.
  - IBM provides a framework for other companies and/or industries to develop internal knowledge graphs.
  - eBay is currently developing a knowledge graph that functions to provide connections between users and the products present on the website.
- Watson is a question answering computer system that can answer questions posed in natural language. It is based on knowledge graphs.
### 3. WordNet - Relation Between Senses
- Nouns, Verbs, adjectives and adverbs of a particular word are grouped into different senses
- Each sense contains glossary and an example sentences
- The types of relationship between different words can be grouped as follows:
  - **Synonym**: A relation between two similar concepts
    - Example: Large is a synonym of big.
  - **Antonym**: A relation between two opposite concepts
    - Example: Large is an antonym of big.
  - **Hypernym**: A relation between a concept and its superordinate
    - A superordinate is all-encompassing.
    - Example: Fruits is the hypernym of mango.
  - **Hyponym**: A relation between a concept and its subordinate
    - Example: Apple is the hyponym of fruits.
1. **Holonym**: A relation between a whole and its parts
   - Example: Face is the holonym of eyes.
2. **Meronym**: A relation between a part and its whole.
   - Example: Eyes is the meronym of human body
### 4. WordNet - Code Demo
- [WordNet ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-03_SemanticProcessing_I/intro_to_wordnet.ipynb)
- We can traverse the graph **downwards** using the **hyponyms** function
- **Meronyms** function to traverse the ‘has part’ relation
- Traversed the graph **upwards** using the **hypernyms** function
### 5. Word Sense Disambiguation
- **Homonymy** is when a word has multiple (entirely different) meanings. For example, consider the word ‘pupil’. It can either refer to students or eye pupils depending on the context in which it is used
- To solve ambiguity problem, the Lesk algorithm is used
- Lesk Algorithm
  - It is unsupervised WSD algorithm based on comparing dictionary definitions of the word and its neighbouring words
  - It chooses the sense with most word overlap between gloss and context
### 6. Word Sense Disambiguation - Code Demonstration
- [Lesk ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-03_SemanticProcessing_I/lesk.ipynb)
- Although the Lesk algorithm could give the correct sense, we had to provide the POS tag of the word as the input for it to perform accurately
## 2. Distributional Semantics Part 1
### 1. Introduction to Session
- Semantic Processing
  1. Grammer is not really necessary to understand natural language
  2. Meaning can be inferred from Context
  3. Distributional Semantics
     a. Word Embeddings
     b. Applications: Chatbots and Sentiment Analysis
     c. IMBD Movie Review Classification
### 2. Inspiration for Semantic Processing
- Most of the communication done nowadays is via text or social media. Here, a more relaxed and informal tone of writing is used yet, it is still packed with information
- The dictionary definitions are not quite straightforward. Understanding a definition refers to understanding all the words within the definition of the word. However, we do not rely on a dictionary every time we don’t understand the meaning of a word.
- You understand the meaning of the word from the overall context of the surrounding words.
- Distributional semantics creates word vectors such that the word’s meaning is captured from its context.
### 3. Geometric Representation of Meaning
- Distributional semantics lets you capture the meaning of the word as vectors. The different aspects of meaning can be captured using geometry. 
- After converting words into vectors, the next step is to perform vector arithmetic!
- A major advantage of representing words as vectors is the ability to compare them through the vector operations
### 4. Cosine Similarity
- The fundamental way of measuring the similarity between two vectors is the **cosine similarity**.
- For smaller θ, the cosine value is close to 1. Such words are called synonymous words
- For θ = 90 and cos(θ) = 0 corresponds to unrelated words.
- For θ values where the cosine value is negative, words are called antonyms.
  $$S(x,y)=cos(θ)=\frac{x.y}{||x||*||y||} $$
  x.y = dot product of the vectors x and y
  ||x||, ||y|| magnitude of 'x' and 'y' respectively
- ![Cosine Similarity](https://i.imgur.com/vBfAm0c.png)
  $$S(Woman,Man)=cos(θ)=\frac{Woman.Man}{||Woman|| ||Man||}$$
  $$Woman.Man=(2)(2)+(12)(6)$$
  $$||Woman||=\sqrt{2^{2}+12^{2}}=\sqrt{4+144}=\sqrt{148}$$
  $$||Man||=\sqrt{2^{2}+6^{2}}=\sqrt{4+36}=\sqrt{40}$$
  $$S(Woman,Man)=cos(θ)=\frac{76}{\sqrt{148} \sqrt{40}}$$
### 5. Bag of Words Representation
- Bag of Words is a representation of text that describes the occurrence of words within a corpus of text, treating each word independently.
- For example, the following text extract from A Tale of Two Cities authored by Charles Dickens can be converted into a bag-of-words representation: 
- ![Bag of Words](https://i.imgur.com/eJP8CeL.png)
- The above table represents the one-hot encoded vector for the text extract. If a word is present in the sentence, a value of ‘1’ is assigned; otherwise, ‘0’ is assigned.
- To understand the relationship between words, cosine similarity can be applied on the one-hot encoded representation of this text corpus
- ![Bag of Words](https://i.imgur.com/CW9vLtN.png)
- Frequency-based representations of word vectors don't contain semantic information
- An alternate way of learning vector representations is required
- The cosine similarity for unrelated words, related words and antonyms is zero. 
- the bag-of-words representation is not the most accurate way to convert words into its vectors. 
- The vectors captured by Bag of Words do not capture the meaning of words. 
### 6. Summary
## 3. Distributional Semantics Part 2
### 1. Intuition of Word2Vec Model
- We can decipher the meaning of an unknown word simply by taking a look at its surrounding words.
- Word2Vec model
  - Step 1: Make a neural network that predicts a word, given the nearby words as shown below
  - ![Step 1 Word2Vec Model](https://i.imgur.com/OF68sh1.png)
  - Step 2: Wait for it to predict well enough. Train the neural network such that the probability of the glitters is the highest in the output layer, as the network is trying to predict glitters as shown below.
  - ![Step 2 Word2Vec Model](https://i.imgur.com/zZmnWlA.png) 
  - Step 3: Find out what it has learnt
    - we are interested in the weight matrices which contain the semantic information, known as word embeddings
    - the word vectors are not found in the output of neural networks but in the weight matrices
- two different algorithms of the Word2Vec
  - Skipgram model
  - Continuous Bag Of Words (CBOW) model
### 2. Recall for Forward Pass
- ![Neural network](https://i.imgur.com/OTql4nP.png)
- different components in a fully connected neural network. 
  - Input Layer
  - Weight Matrix ($W_{1}$)
  - Hidden Layer 1
  - Activation function of layer 1 ($f_{1}$)
  - Weight Matrix ($W_{2}$)
  - Hidden Layer 2
  - Activation function of layer 2 ($f_{2}$)
  - Weight Matrix ($W_{0}$)
  - Output Layer
  - Activation function of output layer  ($f_{0}$)
- The dimensions of the weight matrix are deduced from the numbers of neurons in the previous layer and in the next layer.
- Number of rows of the weight matrix = Number of neurons in the previous layer
- Number of columns of the weight matrix = Number of neurons in the next layer
- Input to the first layer: 
- Output of the first layer:
- Input to the second layer:
- Output of the second layer:
- ![Neural Network notations](https://i.imgur.com/6aFBZKE.png)
### 3. Input Data for CBOW
- The Skip-gram model predicts words within a certain range before and after the input word.
- Continuous Bag of Words predicts the middle word based on the surrounding words.
- ![CBOW](https://i.imgur.com/TISSluI.png)
- Words can not be fed into neural networks.
- We need to encode these words into a numeric input using One Hot Encoding
- The length of OHE vector depends on the vocabulary size.
- ![One Hot Encoding](https://i.imgur.com/d0sCxRu.png)
### 4. Training of CBOW Model
- You decide the number of neurons in the hidden layer according to the number of dimensions that you want in your word embeddings.
- The number of neurons in the input layer is equal to the vocabulary size.
- The size of the weight matrix = (the number of neurons in the previous layer, the number of neurons in the next layer)
- The output of the first hidden layer is calculated by taking the average of the input vectors
- ![img](https://i.imgur.com/nnlTpSK.png)
- The output of the neural network will not give a one hot encoding vector of upGrad. As the output layer has the activation function of softmax, we will train the network such that the probability of the target word is high in the output. 
- The neural network uses a backpropagation algorithm that compares the actual output and predicted output and tries to minimise the loss
- weight matrices are updated after training for all the training samples that were defined earlier.
### 5. Weight Matrices
- Word embedding is the OHE of the word multiplied by the weight matrix.
- Weight matrices are word embeddings
- Every row of weight matrix is a word vector
- Size of the word embeddings can be much smaller than the OHE representations
- Multiplication of OHE with the embedding matrix is equivalent to a lookup
- The word embedding of a word not only captures the meaning of the word but also reduces the dimensions of the word vector.
- The neural network learns by minimizing the loss function and maximizing the dot product between the input word vector and the output word vector. 
### 6. Skip-Gram Model
- In the case of skip-gram, we try to predict the context words given the target word. So, the training data for the skip-gram model for the context size 1 looks like this.
- ![Skip-Gram](https://i.imgur.com/8c4E5R1.png)
- The input of CBOW becomes the output of skip-gram and vice versa
- |Model | X(input) | Y(output) |
  |------|-----------|----------|
  |CBOW|[with, has] | upGrad |
  |Skip-Gram|upGrad|[with,has]|
- The architecture of skip-gram is the same as the CBOW model.
- The neural network is a shallow neural network with 1 hidden layer.
- The hidden layer has a linear activation function, whereas the output layer has the softmax activation function
- The difference appears when you perform forward pass and backpropagation.
- The main difference is in the output of the first layer, which appears when you take  the average of two input words in CBOW, but it is not necessary to consider the average of the input words, as only one input word is present in the skip-gram model.
- ![Skip-Gram Model formulae](https://i.imgur.com/Lb0b6DS.png)
- The **input vector** represents the current/target word and is simply represented as a one hot encoded vector. 
- The **output vector** size depends on vocabulary size
### 7. Code Demonstration - Gensim Part 1
- you can obtain accurate word vectors by changing the parameters such as vector_size, epochs and max_vocab_size of the Word2Vec function
- the loss decreases with an increasing number of epochs
### 8. Code Demonstration - Gensim Part 2
- [Gensim ![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajuMopidevi/Machine-Learning-and-Artificial-Intelligence/blob/main/05-03_SemanticProcessing_I/w2v.ipynb)
### 9. Summary
# 4. Semantic Processing II
## 1. Industry Applications of Distributional Semantics
### 1. Architecture for Binary Classification
- In binary classification, if  given a pair of words,  it predicts if they are in each other’s context. The input to the input layer will be concatenation/addition/other heuristic of the OHE of a pair of words. The output neuron will predict 1 if the pairs occur in each other’s context or will output 0 if the pair does not occur in each other’s context
- 
### 2. Training Data for Negative Sampling
### 3. Text Pre-Processing - Part 1
### 4. Text Pre-Processing - Part 2
### 5. Code Demonstration - Part 1
### 6. Code Demonstration - Part 2
### 7. Summary
## 2. Topic Modelling
### 1. Introduction
### 2. Topic Modelling
### 3. Non-Negative Matrix Factorisation
### 4. Code Demonstration: Topic Modelling on IMDb Review
### 5. Summary
## 3. Additional - Topic Modelling
### 1. Matrix Factorisation Based Topic Modelling
### 2. Probabilistic Model
### 3. Probabilistic Latent Semantic Analysis(PLSA)
### 4. Expectation Maximization in PLSA
### 5. Comprehension - Multinomial Distribution in Topic Modelling
### 6. Latent Dirichlet Allocation ( LDA)
### 7. LDA - An extension of PLSA
### 8. Use LDA to Generate a Corpus
### 9. Parameter Estimation using Gibbs Sampling
### 10. LDA in Python - I
### 11. LDA in Python - II
### 12. LDA in Python - III
### 13. Summary
