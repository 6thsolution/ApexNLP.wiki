

<div align="center">
<img  src="https://raw.githubusercontent.com/6thsolution/ApexNLP/master/pipeline-arch.png" width="500" height="708" />
<p><i>Pipeline Architecture for ApexNLP</i></p>
</div>

**ApexNLP** allows you to add new languages to its main pipeline. Below you can see how it works

1. First it needs a [`Dictionary`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/dict/Dictionary.java) for target language. It can be created using [`DictionaryBuilder`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/dict/DictionaryBuilder.java)
2. Each sentence is subdivided into words using a [`Tokenizer`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/tokenization/Tokenizer.java)
3. Next, each token is tagged with [`Tagger`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/tagger/Tagger.java) and can take multiple [`Tags`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/dict/Tag.java)
4. Next step called **Named Entity Detection**. The basic technique we will use for entity detection is chunking, we search for interesting [`Entities`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/ner/Entity.java) in each sentence using created [`TaggedWords`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/tagger/TaggedWords.java) in previous step.  [`RegExChunker`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/ner/regex/RegExChunker.java)use a deterministic finite automata([dfalex](https://github.com/6thsolution/ApexNLP/tree/master/dfalex)) to find [`ChunkedParts`](https://github.com/6thsolution/ApexNLP/tree/master/dfalex) by predefined patterns.
5. Then, we will convert all chunked parts to an [`Event`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/model/Event.java) class
6. In the last step, [`StandardParserBase`](https://github.com/6thsolution/ApexNLP/blob/master/apex/src/main/java/com/sixthsolution/apex/nlp/parser/StandardParserBase.java) will binds all these classes and call them sequentially.

Now, for each new languages you should do all these steps. First you need to create a module named `yourLang-nlp`, then create all needed classes. 