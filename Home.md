# Project Description
 CRFSharp is Conditional Random Fields implemented by .NET(C#), a machine learning algorithm for learning from labeled sequences of examples.

# Overview
CRFSharp is Conditional Random Fields implemented by .NET(C#), a machine learning algorithm for learning from labeled sequences of examples. It is widely used in Natural Language Process (NLP) tasks, for example: word breaker, postaging, named entity recognized and so on.

 CRFSharp (aka CRF#) is based on .NET Framework 4.0 and its mainly algorithm is similar with CRF++ written by Taku Kudo. It encodes model parameters by L-BFGS. Moreover, it has many significant improvements than CRF++, such as totally parallel encoding, optimizing memory usage and so on. 

 Currently, when training corpus, compared with CRF++, CRFSharp can make full use of multi-core CPUs and use memory effectively, especially for very huge size training corpus and tags. So in the same environment, CRFSharp is able to encode much more complex models with less cost than CRF++.

The following screenshot is an example that CRFSharp is running on a machine with 16 cores CPUs and 96GB memory.
![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=crfsharp&DownloadId=600636)
The training corpus has 1.24 million records with nearly 1.2 billion features. From the screenshot, all CPU cores are full used and memory usage is stable. The average encoding time per iteration is 3 minutes and 33 seconds.

Besides command line tool, CRFSharp has also provided APIs and these APIs can be used into other projects and services for key techincal tasks. For example: WordSegment project has used CRFSharp to recognize named entity; Query Term Analyzer project has used it to analyze query term important level in word formation and Geography Coder project has used it to detect geo-entity from text. For detailed information about APIs, please see section [Use CRFSharp API in your project] in below.

 To use CRFSharp, we need to prepare corpus and design feature templates at first. CRFSharp's file formats are compatible with CRF++(official website:http://crfpp.googlecode.com/svn/trunk/doc/index.html). The following paragraphs will introduce data formats and how to use CRFSharp in both command line and APIs

# Training file format
Training corpus contains many records to describe what the model should be. For each record, it is split into one or many tokens and each token has one or many dimension features to describe itself. 

 In training file, each record can be represented as a matrix and ends with an empty line. In the matrix, each row describes one token and its features, and each column represents a feature in one dimension. In entire training corpus, the number of column must be fixed.

 When CRFSharp encodes, if the column size is N, according template file describes, the first N-1 columns will usually be used as input data to generate binary feature set and train model. The Nth column (aka last column) is the answer that the model should output. The means, for one record, if we have an ideal encoded model, given all tokens’ the first N-1 columns, the model should output each token’s Nth column data as the entire record’s answer.

 There is an example (a bigger training example file is at download section, you can see and download it there):
| !          | PUN | S              |
| Tokyo      | NNP | S_LOCATION     |
| and        | CC  | S              |
| New        | NNP | B_LOCATION     |
| York       | NNP | E_LOCATION     |
| are        | VBP | S              |
| major      | JJ  | S              |
| financial  | JJ  | S              |
| centers    | NNS | S              |
| .          | PUN | S              |
|            |     |                |
| !          | PUN | S              |
| p          | FW  | S              |
| '          | PUN | S              |
| y          | NN  | S              |
| h          | FW  | S              |
| 44         | CD  | S              |
| University | NNP | B_ORGANIZATION |
| of         | IN  | M_ORGANIZATION |
| Texas      | NNP | M_ORGANIZATION |
| Austin     | NNP | E_ORGANIZATION |
The example is for labeling named entities in records. It has two records and each token has three columns. The first column is the term of a token, the second column is the token’s pos-tag result and the third column is to describe whether the token is a named entity or a part of named entity and its type. The first and the second columns are input data for encoding model, and the third column is the model ideal output as answer.

In above example, we designed output answer as "POS_TYPE". POS means the position of the term in the chunk or named entity, TYPE means the output type of the term. 

For POS, it supports four types as follows: 
S: the chunk has only one term 
B: the begin term of the chunk 
M: one of the middle term in the chunk 
E: the end term of the chunk 

For TYPE, the example contains many types as follows: 
 ORGANIZATION : the name of one organization 
 LOCATION : the name of one location 
 For output answer without TYPE, it's just a normal term, not a named entity. 

# Test file format
Test file has the similar format as training file. The only different between training and test file is the last column. In test file, all columns are features for CRF model.

# CRFSharp command line tools
CRFSharpConsole.exe is a command line tool to encode and decode CRF model. By default, the help information showed as follows:
 Linear-chain CRF encoder & decoder by Zhongkai Fu (fuzhongkai@gmail.com)
**CRFSharpConsole.exe** [parameter list...]
**-encode** [parameter list...] - Encode CRF model from given training corpus
**-decode** [parameter list...] - Decode CRF model to label text
**-shrink** [parameter list...] - Shrink encoded CRF model size 

 As the above information shows, the tool provides two run modes. Encode mode is for training model, and decode mode is for testing model. The following paragraphs introduces how to use these two modes.
