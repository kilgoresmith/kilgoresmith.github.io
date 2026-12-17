---
title: Technical Assignment 2 - Collection Builder Demo
order: 9
part: Assignments
---

## *Using Collection Builder to showcase Tibetan manuscripts and associated images*

While some academics are content with the small group of experts in their subfields reading and reacting to their work, others may aspire for their work to reach people outside of their narrow scholarly community or the occasional classroom. For the most part, I am in the latter camp, hoping that some of my work may contribute to the living communities of users of the materials with which I work. Since I have significant experiences living in Buddhist and Hindu devotional communities in South Asia, and have developed numerous personal connections with local scholars, I am often thinking about how my own work can speak back to the conversations they are having, as well as support them in some ways to achieve their own objectives. This goal exists in tandem with another personal goal, which is to make work with textual materials in Tibetan more accessible for students by locating, transcribing, collating, translating and commenting on the material. For this demonstration, I have included title pages of manuscripts since they show some artistic qualities in the title borders, as well as some of the types of calligraphic scripts.

One of the ways I can potentially do that is to makes materials that I collect easily available to students and scholars online, curated in easy to access locations. Though I primarily work with texts, those texts often have associated images such as stylized portraits of authors or significant figures painted in monasteries and temples, as well as significant material or bibliographical features that cannot be easily described. Adding color images to articles and books can be costly in terms of limited publication space or pages. Therefore, having associated web spaces to curate images of important features of texts and other visual art associated with the works can be a powerful addition to my overall goals of making the materials I work with more accessible to Tibetan and Himalayas scholars and transnational students.  

In order to build the collection, I followed the steps provided in the instructions on [Collection Builder](https://collectionbuilder.github.io/cb-docs/), which was generally not that complicated once I understood the flow and movement of information between the metadata csv file in the data folder, the target files in the objects folder and the essay site directions in the configuration file (_config.yml). I made a few mistakes: My first was that my files were too large so I had to compress them below 500kb. Also I was not able to figure out which folder that the images were pulled from and in any case the images did not load so I dropped them in /objects/ /data/ /thumbs/ and /small/ which is very inefficient. Finally I didn't put the small and thumb columns in the metadata. My first attempt to fix the issue by adding the "format" column in my metadata file (which Collection Builder says is needed but I forgot on my first try) did not work.

I initially skipped creating columns for "thumbs" and "small" since I did not think they were necessary. Thanks to Brandon Walsh for  technical assistance! I plan to expand this collection with images of monastery wall paintings and statues of some of the authors of the texts and the locations of the pilgrimage guides.

[Advice from Collection Builder if using one's own images](https://kilgoresmith.github.io/assets/img/cb_image.png)
**I'm not sure if I had to do this but I did...**

[The Tibetan Manuscript tile page demo collection](https://kilgoresmith.github.io/browse.html)
**A simple example of a Collection of Tibetan manuscripts title pages.**
