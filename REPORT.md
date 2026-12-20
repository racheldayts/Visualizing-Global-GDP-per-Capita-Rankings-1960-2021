**Questions and Data**

When I started thinking about this project, I was really interested in how rankings of countries by GDP changed through the years, and how it tied into historical events. So, I created a bar chart race that shows the top 10, 15, or 20 countries based on GDP. I found my dataset on Kaggle, and it represents GDP per capita values of countries from the years 1960 to 2021. Before digging deeper into this, it is important to know the difference between GDP and GDP per capita. GDP is the total market value of goods and services in a country, while GDP per capita is GDP divided by the total population of the country. They are different ways to measure how an economy is doing, and the data that my project uses is GDP per capita. Although this was different from my initial impression, it made me even more curious about how different rankings are based on pure GDP than GDP per capita, and what explains the rankings this way.

In order to prepare the data, I looked into it and any missing values it had. Each year had several missing values, but I quickly realized that it was often due to the country not existing as an independent nation yet or having unavailable historic economic data. So, instead of replacing these values, I just excluded null values in my calculations. When creating both my animation and static image, I created a function to find the top N countries in a certain year, and I made sure to check whether the value was null or not. After examining the data further as well, I saw values for areas that were not countries, such as “High income” and “Euro Area,” so for the animation, I made sure to remove them in my top N function if they ended up in my list, and I removed them from my dataframe for my static image. In order to prepare the data for my static image as well, I used transform_fold in my Altair chart in order to convert wide data into long data, since each year was its own column rather than in a column of years like Altair expects.

**The Insight**

By looking at the animation, my main insight is that global GDP per capita rankings shift considerably over time, especially between 1960 and 2021, with smaller countries such as Monaco, Liechtenstein, and Luxembourg tending to dominate the highest GDP per capita rankings through the years, with Monaco maintaining its top position for an extended period. However, despite having a significantly larger population, the United States is still in the top 10 through some years (ranking 9th in 2021 with a GDP per capita of $70,249), highlighting its strength as a global economic power. 

**Static vs. Animated**

**Static**:

<img width="546" height="441" alt="Screenshot 2026-12-20 at 2 41 57 PM" src="https://github.com/user-attachments/assets/e6fd91d2-bb59-440a-b8e3-8f06d1e302e1" />

**Animation Screenshots**:

<img width="1160" height="483" alt="Screenshot 2026-12-20 at 4 32 53 PM" src="https://github.com/user-attachments/assets/e713080d-7d30-4698-80c7-e151a3c1ed3a" />



<img width="1137" height="450" alt="Screenshot 2026-12-20 at 4 33 34 PM" src="https://github.com/user-attachments/assets/98f5fabc-b07e-4246-968c-afa21f4786fd" />



<img width="1143" height="460" alt="Screenshot 2026-12-20 at 4 33 52 PM" src="https://github.com/user-attachments/assets/46c3845f-9f53-4d8b-8d8a-ebbcad84cf49" />


When you compare the static image to the animation, it becomes clear which one wins. Although using a multi-line chart is one of the best alternatives for my animation, it ends up being very crowded and difficult to read. It shows the countries that appeared in the top 20 at least once from 1960-2021, but because these countries change, there are about 40+ countries on the chart at once. To add, it is difficult to see when countries overtake others, which countries are in a certain ranking (even with a legend), as well as the values of a countries’ GDP per capita at any given time. There was another option of using a bar chart; however, this would only allow me to capture the rankings for a singular year, wouldn’t show all the insights in one or any of them at certain points, and it would be difficult to show all 62 years without 62 bar charts.

You can see the insight easier with the animation because it is clearly shown explicitly which countries are in the top 10, 15, or 20 at any given year, while it is difficult to be able to tell through several years in the static chart. Since there are also so many countries in the static image, it is harder to match the country to the color, so the viewer may not notice that many of the top countries are smaller in population, which is an important insight. Although you can tell that rankings change throughout the years, it is hard to see exact values on the static image and which countries exactly are in the rankings, which the animation shows clearly. With the animation, it is easy to see when one country takes over another, a certain GDP per capita value for each country in the ranking, and you also get announcements when a new country becomes the leader, which makes it much clearer. The static visualization does provide one added benefit, however, which is that you are able to see GDP per capita changes throughout 62 years all at once, which makes it easier to examine long term trends.

**Design Decisions**

For the animation, I decided to encode GDP per capita values using the horizontal length of each bar (the x-axis), and had the vertical position/y-axis represent each country’s ranking for each year. Color is used to distinguish countries, with each country having its assigned color throughout the animation. The height of each horizontal bar is the same, while the width changes throughout the animation to be proportional to the x-axis based on the value of the countries’ GDP per capita that given year.

For the key, I used country code because it distinguishes each country and remains the same throughout the animation, so it is reliable to key on so that each bar represents the correct country throughout the years. I chose the animation speed through experimentation, where I chose different values for delay and duration, and adjusted them through trial and error to find a balance between slow enough for the viewer to be able to catch information but fast enough not to become too prolonged. For easing, I used d3.easeLinear, which is linear easing, because the animation is moving through time, so we want consistent speed through it all.

On top of the bar chart race with a scrubber, I added a highlight to the top bar and an announcement when a country becomes the new leader to make the information more visible to the viewer. However, the viewer interaction I specifically added was a dropdown menu that allows viewers to choose if they want the animation to display the top 10, 15, or 20 countries, giving viewers control over how much information they want displayed.

**Limitations**

Although the animation presents the insights clearly, there are still limitations that come along with it, such as possibly misleading the viewer. Since there are multiple types of GDP, such as nominal GDP, real GDP, GDP per capita, etc., then if the viewer doesn’t see the title in the animation, it could mislead them to make conclusions about countries based on the wrong kind of GDP. As seen by the data, smaller countries often dominate the top rankings of GDP per capita, but many of the same countries are not present in the nominal GDP ranking through the same years. With more time, I would include multiple animations from different datasets to show how rankings across different types of GDP values compare as well, also making the distinction clearer to the viewer.

**References**
I based my animation on the Bar Chart Race from the D3 Gallery in Observable found at https://observablehq.com/@d3/bar-chart-race as well as Lecture 21 from our Data Visualization lecture, which can be found at https://observablehq.com/@data-viz70/lecture-21. 

My dataset is from Kaggle, and can be found at https://www.kaggle.com/datasets/yapwh1208/countries-gdp-2012-to-2021. 

Other resources I used to help me code include documentation like:
- https://d3js.org/d3-scale-chromatic/categorical
- https://altair-viz.github.io/user_guide/transform/fold.html
- https://d3js.org/d3-selection/modifying
