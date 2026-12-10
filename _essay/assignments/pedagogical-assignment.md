---
title: Pedagogical Assignment - Spacial Data Visualization with Kepler.gl
order: 7
part: Assignments
---

## Pedagogical Reflection on Kepler.gl demonstration reflection
  
 &nbsp;&nbsp;&nbsp;&nbsp;  I think that despite some technical hiccups and a somewhat rushed preparation process (our group went first and moved our presentation date earlier, and some of our group members were sick and traveling during the two weeks before our presentation), Autumn, Ken and I did a good job demonstrating some of the core functionalities of Kepler.gl, an opensource free spacial data visualization tool. Autumn’s succinct introduction did well to interest the audience and inform them of the key functions of Kepler to skip the use of complex or expensive software for relatively simple visualization tasks. Ken’s well-paced use-case demonstration of South Korean library type and usage data from the South Korean government open data website was also interesting as a look at how one can retrieve data, perform an important preparation task (such renaming the column headings into English) and demonstrate some basic functionalities of the tool.<br>
&nbsp;&nbsp;&nbsp;&nbsp;  However, merely performing an introduction and demonstration of a technical tool or process was not the entirety of the intention of the assignment, which I realized after the fact upon reflection and reading feedback from the instructors. Hindsight is often 20/20. Indeed, a key part of the purpose of the presentation was to model and practice giving hands-on practical experience with a basic tool. After we were unable to get classmates to successfully process geolocated data from the National Park database in Open Refine, hastily continued the presentation, and I think my demonstration of the National Park data and the UFO datasets together did not allow students to play with the tool on their own supported by the presenters as a team. In a way, my section of the presentation was another demonstration that had a significant amount of redundancy with Ken’s, other than showing how one can animate the visualizations by time and look for patterns in the data.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;  I also agree with Ken’s reflection that it may have been helpful as we planned the presentation to frame it in terms of developing and asking specific research questions. For example, beginning with curiosities around National Park visits by park and US geographical region over time. Then demonstrating the tool’s ability to help us visualize the question and identifying potential trends in the data. The next step from that would be to look in the data itself and do some simple quantification to see what the actual numbers may tell about those questions and develop some simple explanation about it. A question that could have brought the National Park dataset and the UFO sighting dataset would be to ask whether there are more sightings in National Parks. Kepler can be used to visualize potential correlates in data that would be difficult to see when merely looking at numbers on a spreadsheet.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;  I also appreciated the feedback about exploring the intentionality behind the creation of “Responsible Datasets,” which could have began an important critical conversation about the politics and social impacts of datasets. In our own work, we can choose what is included and excluded from datasets that we build and ask why what may or may not be included in the datasets from archives we use in our work. Critical data questions can then open up a line of inquiry about power, access, privilege and so forth that we may have previously not given much thought. These were missed opportunities.


## DH Intro Kepler.gl Presentation Lesson Plan

[Downloadable PDF of the Lesson Plan below](http://kilgoresmith.github.io/assets/img/dh_8991_Hall_Park_Smith_Kepler_Workshop_Planning.pdf)

Autumn Hall, Ken Park, Michael Smith 

Nov 19, 2026 

BEFORE PRESENTATION: Send OpenRefine download guide and dataset to class 

Presentation Outline 

1. Autumn - Intro to Kepler/open source mapping (video, general explanation etc.) 10 minutes 

	-See video below 

2. Ken - Shows examples from South Korean govt open data sets on libraries 15 minutes 

3. Live Use Case with National Parks 25 minutes 

a. Autumn - teaches OpenRefine together with lat long pulling 

b. Michael - Plug the Geosource spreadsheet to Open Refine, play around with functionalities 

4. Michael - shows examples of how this is used with National Park data from Responsible Datasets, demonstrating general functionalities. Add UFO data to show how multiple location datasets can overlap. Demo the animated timelapse feature. Discuss other potential data from various websites, such as Charlottesville city data, Responsible Datasets, datasets from literature projects (places of poetry, Exploring Datasets, etc.). 10-15 minutes. 

[if you have good address data and dont want to use OpenRefine can use something like https://www.geoapify.com/tools/geocoding-online/ 

5. Talk about downfalls/concerns 3-5 minutes 

[ufo_sightings.csv](https://corgis-edu.github.io/corgis/datasets/csv/ufo_sightings/ufo_sightings.csv)

General Kepler intro and demo video from [Kepler](https://www.youtube.com/watch?v=b8wKEY4dlvg)


Goals: 

How to find a data set, prepare it for Kepler.gl visualizations, and play with Kepler. 
How to make a sample dataset with a csv file. 
Some projects that (maybe) used this tool and can use this tool. 
Presentation structure: 
Send data set for them to use and walkthrough how to make what we want them to use.  
Have them pull a dataset from a website like the Responsible Datasets, have them clean it up in Open Refine first.  
Use an existing project examples of mapped poetry for an example (places of poetry) 
Include sets of poems for an annotated bib.  
Include a short tutorial video 
Use at least 3 use case examples that each of us walk the class through that is related to our own work and interests. For example, I can discuss the poem by place options and examples.  
 

Example Datasets: 

[Charlottesville City Open Data](https://opendata.charlottesville.org)

 

[Places of Poetry](https://www.placesofpoetry.org.uk)

Drawback: no open dataset for download 

[Poetry Atlas](http://www.poetryatlas.com)

Drawback: no open dataset for download, commercial site? 

[African American Poetry: A Digital Anthology](https://scalar.lehigh.edu/african-american-poetry-a-digital-anthology/index) 

[Amardeep Singh, Ed. African American Poetry: A Digital Anthology. Lehigh University, 2024.](https://scalar.lehigh.edu/african-american-poetry-a-digital-anthology/index)



Exploring Datasets 1: [Books of Poetry by Black Poets Published by Decade](https://scalar.lehigh.edu/african-american-poetry-a-digital-anthology/exploring-datasets-1-books-of-poetry-by-black-poets-published-by-decade)

Exploring Datasets 2: [Mapping African American Poetry, 1850-1944](https://scalar.lehigh.edu/african-american-poetry-a-digital-anthology/mapping-african-american-poetry-1850-1944)

Exploring Datasets 3: [Gender and African American Poetry in the Archives](https://scalar.lehigh.edu/african-american-poetry-a-digital-anthology/exploring-datasets-3-gender-and-african-american-poetry-in-the-archives)

-Project inspired by historical bibliographical work; authors suggest adding a heat map to show density or an animate version showing density over time. 

This dataset for the Gender and African American Poetry in the Archives project is available (for download as .csv)[https://www.responsible-datasets-in-context.com/posts/african-american-periodical-poetry/aa-periodical-poetry.html]

[Singh, Amardeep, and Kate Hennessey. 2024. “African American Periodical Poetry (1900-1928).” Edited by Melanie Walsh, Anna Preus, Amardeep Singh, Sylvia Fernandez, and Miriam Posner. Responsible Datasets in Context, July 1](https://www.responsible-datasets-in-context.com/posts/african-american-periodical-poetry/aa-periodical-poetry.html)

List of sources for data for teaching DH: 

[Responsible Datasets](https://scholarslab.lib.virginia.edu/blog/interesting-digital-humanities-data-sources/)

See Zotero folder for the 10 sources for the shared Zotero for the pedagogy presentation 

Kepler site 
Use cases 
Open source 
https://youtu.be/0G8tiGd7RBQ?si=zSFmgQHTvabgIygU 

(Open Refine)[https://guides.library.cornell.edu/dataden/openrefine]

(Kepler Github site)[https://leadr-msu.github.io/kepler-gl/]

(Kepler User Guide from Kepler)[https://docs.kepler.gl/docs/user-guides]

 
