---
title: Annotated Bibliography - DH Tibetan Textual Studies Projects
order: 6
part: Assignments
---

## Annotated bibliography – A use case test and evaluation of Consensus

**Introduction**  
One of my dissertation advisors recently asked me to work on a bibliography of recent scholarship on the advance of LLM applications for corpus level research on Tibetan language literatures. My research topics include investigations into literary questions related to genre, features, functions, trends, tropes and so forth in Tibetan language biography and written song collections from the 16th-18th century Nepal Himalayas, specifically late 17th and early 18th century autobiographical songs collections from the western Nepal Himalayas such as the Dolpo region. Therefore, I restricted my search to the broad genres of biography, song and poetry. Since the field is advancing rapidly, I restricted my results to the past 10 years (admittedly generous).  

LLM usage note: I used Consensus (www.consensus.app), logged in through a complimentary UVA account, to conduct searches for Digital Humanities in Buddhist Studies. The UVA Library guide for Consensus notes that one of the advantages of Consensus over commercially available LLMs are that since Consensus’ queries begin with searches of peer reviewed articles and books, it is immune to hallucination of sources. On the other hand, it is not as strong for exhaustive searches in the Humanities and Arts where many publications are in books (which it may not have access to) and non-textual materials such as audio visual production (https://guides.lib.virginia.edu/consensus). Its summaries are based on searches of the articles and books themselves (which I think does not necessarily preclude hallucinated data in a summarization). This was an exploratory and experimental exercise, as it was the first time I used Consensus. I have included my own prompts to Consensus’ chat box and (non AI) summaries Consensus returned:
Prompt 1. “Digital Humanities approaches in Tibetan language Buddhist Studies with biographies, songs and poetry.”  36.7K results (!?!)
	
**Summary results:** Consensus’ summary included citations to specific articles as examples and a self-generated chart of four Tibetan digital corpus development projects. grouped findings into three categories: 1) Digitization pipelines to make texts machine readable, 2) “computational methods for tracing intertextuality and authorship” and 3) digital documentation of contemporary folk and song. A fourth category not explicitly identified by Consensus’ summary but featured in its results include articles about literary analysis and textual and intellectual historical developments of song (mgur) and biography (rnam thar) that do not explicitly investigate questions of intertextuality or authorship. Consensus concluded Categories 1 and 2 are most applicable to my research topics. 

***Section 1: Digitization and corpus development projects:***

**1. Marieke Meelen, Élie Roux. (2020). “Meta-dating the PArsed Corpus of Tibetan (PACTib)”
International Workshop on Treebanks and Linguistic Theories (TLT). DOI: https://aclanthology.org/2020.tlt-1.3/.**  
*Description of creating and adding metadata to scanned and OCR Tibetan book and manuscript images, including those found on the Buddhist Digital Resource Center site.*

**2. Zach Rowinski, Kurt Keutzer (2016) “Namsel: An Optical Character Recognition System for Tibetan Text”. Himalayan Linguistics. DOI: https://escholarship.org/uc/item/6d5781k5.**  
*Though dated, this article reports the early efforts and successes of developing OCR for Tibetan uchen (headed) texts, including handwritten manuscripts. In some ways, it is useful as a historical report of the development of digital tools for Tibetan manuscripts.*

**3. Rachel M. Griffiths. (2024). “Handwritten Text Recognition (HTR) for Tibetan Manuscripts in Cursive Script.” Revue d’Etudes Tibétaines, no. 72, July 2024, pp. 43-51, 2024/09/26. DOI: https://epub.oeaw.ac.at/?arp=0x003f63e4.**  
*This article describes some of the challenges digital scholarship has faced in developing tools to work with handwritten cursive Tibetan materials. My own work primarily involves the transcription, collation and translation of handwritten Tibetan language manuscripts, may of which are written in various forms of calligraphy or cursive, which took me a few years to read. Therefore, the results of this article as well are important for my own development of more efficient workflows for distant or “middle” reading of those texts, along with newer tools such as Yigdzin from the Buddhist Digital Resource Center.*

**4. Almogi, O., Dankin, L., Dershowitz, N., & Wolf, L. (2019). A Hackathon for Classical Tibetan. Journal of Data Mining & Digital Humanities, Special Issue on.... https://doi.org/10.46298/jdmdh.2047.**  
*This article describes the results of the Hackathon to create digital tools for analyzing Tibetan texts, including developing a stemmer and segmenter. It is useful in its description of some of the earlier challenges facing the development of machine learning tools for analyzing handwritten Tibetan texts.*


**5. Buddhist Digital Resource Center. “Transforming Tibetan Text Digitization: BDRC's Groundbreaking OCR Project”. 9 August 28, 2024). https://www.bdrc.io/blog/2024/08/28/transforming-tibetan-text-digitization-bdrcs-groundbreaking-ocr-project/.**  
*This blog article describes the development and release of Yigdzin a new Tibetan Manuscript OCR and HCR tool developed using machine learning. It is available and free to use at https://ocr.bdrc.io/uploads. The purpose of the project is to allow those who have not studied Tibetan calligraphic scripts to be able to transfer them into digitized machine readable documents. Accuracy is insufficient for manuscript collation, but highly useful for distant reading and conducting searches for strings such as named entity recognition and so forth.*

**6. Marcus Bingenheimer. “Digital Tools for Buddhist Studies” in Introductions to Digital Humanities – Religion. Edited by Claire Clivaz, Charles M. Ess, Gregory Price Grieve, Kristian Petersen and Sally Promey, Volume 2, 2021, 3-29.**
*This chapter discusses three types of digital work in Buddhist studies: 1) digital editions, 2) digital tools (dictionaries, bibliographies, catalogues, etc.), and 3) the application of computational methods on data.*
*1. Digital Editions. Gives and overview of digital online collections of Buddhist canonical texts in Pāli, Chinese, Tibetan, Sanskrit, and “Thematic Collections” organized around geography, individual collections, topics or genres. The authors classify and discuss the canonical projects in terms of the Pāli Canon, Chinese Canon, Tibetan Canon, Sanskrit Canons, Thematic Collections, and Multilingual Projects.*
*2. Digital Tools for Scholarship. 
This section of the chapter provides an overview of projects that have been developed for translators and scholars of Buddhist Studies, though with the advent of LLMs, including bespoke LLMs for Buddhist textual work such as dharmamitra.org, this list of tool is already somewhat dated. They list projects related to lexicography, searchable catalogues, and online bibliographies (and bibliographies of bibliographies!).*
*3. Application of computational methods on data.
The final section of the chapter discusses DH computational methods that are new and in flux, including those borrowed from other disciplines. An example is the TACL (“Textual Analysis for Corpus Linguistics”) developed by Michael Radich and Jamie Norrish, Geographic and SNA projects, and “Historical network analysis that can help us to identify key-players or cliques in past and present Buddhist networks, and answer questions regarding patronage or the flow of information over time through the networks of monastic and lay-practitioners” (25-26).*
*Bingenheimer’s bibliography could be useful for my work. His list of Digital Canonical Projects for Tibetan is limited, since it leaves out the 84000 project (www.84000.co), Khyentse Vision Project, and Tsadra Foundation’s online repository (www.tsadra.org).
The social network or mapping project at Dharma Drum’s Library and Information visualization platform would be a possible model to emulate in the future.* 

***Section 2: LLM computational methods for studying intertextuality and authorship.***

**7. Sebastian Nehrdich, Kurt Keutze. (2026). “MITRA: A Large-Scale Parallel Corpus and Multilingual Pretrained Language Model for Machine Translation and Semantic Retrieval for Pāli, Sanskrit, Buddhist Chinese, and Tibetan”. DOI: https://arxiv.org/pdf/2601.06400.**  
*This article outlines the effectiveness of MITRA at www.dharmamitra.org, which also offers OCR tools for manuscripts, though the accuracy for handwritten calligraphic manuscripts is low. Dharmamitra searches semantic parallels from millions of pages of digitized Tibetan, Chines, Pali and Sanskrit texts, providing the user summaries related to search strings and lists of text with links to relevant passages along with English translation. The translation tool is especially powerful as it is above 90% accurate in its renderings, though subject to error.*

***Section 3: Recent publications on literary analyses of biographies (rnam thar) and songs (mgur) and song collections (mgur ’bum).***

**8. Ducher, C. (2019). From Song to Biography and from Biography to Song: The Use of gur in Marpa’s namthar. Life Writing, 17, 205-219. https://doi.org/10.1080/14484528.2019.1621444.**  
*This article on the biographies and songs of Marpa Lotsawa investigates a key question that I broach in my MA Thesis on Orgyan Tenzin’s short biography and will play a part of the investigation of Orgyan Tenzin (and others’) song collections in my dissertation: the relationship between song collections and biographies, and the functions of song (mgur) in the transmission of religious ideas, ethics, and practice. The authors explore some of the historical and literary antecedents of Marpa’s songs from Tīlopa’s dohās and the use of those songs in the development of his many biographies, describing the importance of songs and biographies in Tibetan Buddhist tradition.*

***Machine learning techniques in Tibetan Buddhist visual arts: thangka painting***

**9. Zhang, H., & Hajianfard, R. (2026). Construction of Thangka Cultural Knowledge Graph and Cross-regional Inheritance Application. Journal of Humanities and Cultural Studies, 1, 37-41. https://doi.org/10.54097/wztmad74.**  
*This article describes the challenges of interpreting and teaching information from Tibetan Buddhist religious visual arts such as thangka paintings out of their traditional cultural contexts in monasteries, temples, shrines and so forth. After years of effort digitizing 2 and 3 dimensional cultural heritage objects and art, most persons now encounter images thangkas and statues in digital formats including museum collections and online art databases. The authors describe initial success with developing a tool they call the Thangka Cultural Knowledge Graph Platform (TCKGP) that uses Knowledge Graph technology to retrieve semantic information on the images sourced from numerous data archives. The platform offers a higher performing tool as a machine readable tool for Tibetan thangka lineage, history, iconography, and so forth. The author discusses three scenarios where the tool may be useful: museum digital curation, online artist training, and cultural education.*

**10. Quintman, Andrew & Schaeffer, Kurtis R. “Synthesizing Image and Text in the Life of the Buddha.” In Digital Humanities and Research Methods in Religious Studies: An Introduction. Edited by Christopher D. Cantwell and Kristian Petersen. Vol. 2. 2021. De Gruyter: Boston. 97-118.**

*This project co-directed by UVA Religious Studies professor Kurtis Schaefffer opens with a discussion of the challenge of studying visual art with their associated literatures in original contexts. The ask how can we improve the academic study of religious visual arts together with their associated literatures and their institutional contexts, when those contexts are far away from the classroom and the images are disassociated with their literary foundations?
What new digital tools or platforms can be developed for teaching and research of related Buddhists images and texts?
Reacts to new turn in humanities to broaden scope of textual studies to “visual, material and performance subcultures” (97), in order to move beyond mere philology in Buddhist Studies, which now studies visual, performance, and material culture alongside textual studies. 
Used Mirador suite to annotated the images with multiple layers and linked particular points and regions of the images to portions of texts.*

*My research, which is primarily textual, could incorporate images of historical figures into the display of the narration of biographies I translate and comment upon. An image mapping application such as Story Maps might be a useful way to guide an online reader through the images in a similar way to this project about the Life of the Buddha.*

***Section 4: Other sources:***

**General Religious Studies**

Introductions to Digital Humanities – Religion
Edited by Claire Clivaz, Charles M. Ess, Gregory Price Grieve, Kristian Petersen and Sally Promey, Volume 2, 2021
 

Lincoln A. Mullen. "The Making of America’s Public Bible: Computational Text Analysis for Religious History" in Introductions to Digital Humanities – Religion. Edited by Claire Clivaz, Charles M. Ess, Gregory Price Grieve, Kristian Petersen and Sally Promey, Volume 2, 2021: 31

Frederik Elwert. "Network Analysis of Religious Texts." Case Studies on Ancient Egyptian and Indian Religion.

**Computational Analysis Methods and Tools:**

Jen-jou Hung, Marcus Bingenheimer, and Simon Wiles, “Quantitative Evidence for a Hypothesis
regarding the Attribution of early Buddhist Translations,” Literary and Linguistic Computing
25, no. 1 (April 2010): 119–134; and Marcus Bingenheimer, Jen-Jou Hung, and Cheng-en Hsieh,
“Stylometric Analysis of Chinese Buddhist Texts—Do Different Chinese Translations of the Gaṇ-
ḍavyūha Reflect Stylistic Features That Are Typical for Their Age?,” Journal of the Japanese Association
for Digital Humanities 2, no. 1 (2017): 1–30.

Datasets for the application of historical GIS to the study of Buddhism can be found at: http://
mbingenheimer.net/tools/socnet/. http://mbingenheimer.net/tools/histgis/. SNA data is available
here: http://mbingenheimer.net/tools/socnet/	

Marcus Bingenheimer, “The Digital Archive of Buddhist Temple Gazetteers and Named Entity
Recognition (NER) in Classical Chinese,” Lingua Sinica 1, no. 8 (November 2015): 1–19. The archive
itself makes c. 250 temple gazetteers available http://buddhistinformatics.dila.edu.tw/fo
sizhi.
