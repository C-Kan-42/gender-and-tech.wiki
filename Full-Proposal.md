# Paths of Men and Women in Tech

## Background
Although women make up 50.8% of the U.S. population and earn 60% of undergraduate degrees, they are still minorities in the tech workforce and even more so in leadership roles
This visualization will feature a force-directed moving bubbles chart to show the distribution and paths of women and men in tech

## Functionality & MVP

1. Using APIs and datasets from the U.S. Census and U.S. Bureau of Labor Statistics, I will create a dataset (in percentages) of women and men with college degrees, in tech companies, and in leadership positions, as well as average compensation
2. There will be 100 bubbles to visualize percentages (e.g. 51 bubbles will be women and colored purple, 49 bubbles will be men and colored yellow)
3. There will be a time aspect: bubbles will move from “birth” to college to career to leadership roles, and there will be a pause and play button (bonus: 2 speeds, fast and slow)
4. As the percentages change, bubbles will move to corresponding categories (e.g. bubble will move from CS degree to software engineering position to CEO)
5. Within the career stage, there will be average salary bins that bubbles will be sorted into
6. Bonus: hovering over a bubble will show the predicted race and gender identity of that percent of the population

## Wireframes
The bubbles will dynamically move from one category to the next, and the timeline playback controls will determine how fast they move. 

![Wireframe](https://docs.google.com/drawings/d/sNqK9vaDFTNRSQHLNoKtUdA/image?parent=e/2PACX-1vRiU5O-qIueltRWyUlmcilFteaCfrSexAfkhIsJ6lZLba5eGnfPdVVb2R9c9NbcDQ0a0I3Uey1Y3zbV&rev=1&h=441&w=624&ac=1)


## Architecture and Technologies

The project will be implemented with the following technologies:
* JavaScript for parsing the data and determining how bubbles will be sorted
* D3.js to create the moving bubble chart
* HTML/CSS to create the visuals
* APIs and datasets from U.S. Census and U.S. Bureau of Labor Statistics

## Implementation Timeline
	
* Day 1: Setup Github repo and access the necessary APIs and set up the data/backend structure

* Day 2: Finish making dataset, and begin learning D3 and how to create moving bubble chart. Goal: Get bubbles to appear. 

* Day 3: Complete sorting logic and get bubbles to move to appropriate categories.

* Day 4: Do styling of page and construct salary bins and sorting. If time left, add hover function for bubbles

## Bonus Features 
* Add hover functionality for buttons, showing race, socioeconomic data, and gender identity for that percentage of population
* Add filters for race, gender identity, immigration status, mothers, etc