This is a simple data visualization script. I got the data from Kaggle. The data set with a simple description can be found [here](https://www.kaggle.com/jboysen/scientist-migrations). The data set contains the following fields:

    orcid_id
    phd_year
    country_2016
    earliest_year
    earliest_country
    has_phd
    phd_country
    has_migrated

Kaggle recommends to find answers to the following questions based on data:
1. Where do most researchers move to?
2. What countries experience the largest ‘brain drain’? As a % of the population?
3. Can researcher migration be predicted?

However, here movement of the researchers was not analyzed to answer the questions listed above and hopefully, that would be done in another post. I just wanted to see the functionality of the plotly package and see how easy it was to create a  plotly dashboard. I say, my experience is positive. Although, I don't know how much biased was the data collection or orcid registration due to numerous factors that could come into play like how familiar were the persons with orcid or how many researchers were motivated enough to keep the orcid data up to date about their location and so on. Anyways, if we simply want to see the visualization capability of a package, the authenticity of the data is the least of our concern :). However, let us just pretend that this data set is a representation of the distribution of worldwide researchers so that we can see something interesting. I wanted to have an idea about the number of PhDs awarded in each country and visualize that on the world map. Another thing I immediately wanted is to see the continent-wise breakdown of the number of PhDs awarded. In this GitHub project, I have shared the jupyter notebook to show the analysis along with the data.