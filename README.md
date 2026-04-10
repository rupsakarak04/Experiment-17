#**EXPERIMENT 17 : Basic Charts and Visual Encoding**

##*AIM*: **To understand and implement different types of data visualization techniques using Matplotlib and Seaborn, and to analyze how visual encoding helps in interpreting data effectively.** 

*THEORY*:

- Data Visualization: Data visualization is the graphical representation of data using charts, graphs, and plots. It helps in: Understanding trends, Comparing values, Identifying patterns and relationships

- Visual Encoding: Visual encoding refers to representing data using visual elements such as: Position (x, y axes), Colour, Size, Shape

-- Types of Charts Used --

1. Line Chart
Shows trends over time
Useful for continuous data

plot() → creates line graph

marker='o' → shows data points

xlabel(), ylabel() → axis labels

title() → chart title

label → identifies each line

legend() → displays label

3. Bar Chart
Used for comparison between categories
Height of bars represents values

bar() → creates bar chart

color → bar color

grid() → improves readability

get_height() → gets bar value

plt.text() → displays text

width → controls bar size

xticks() → sets labels

5. Histogram
Shows frequency distribution of data
Groups data into bins

bins → number of groups

7. Scatter Plot
Shows relationship between two variables
Helps identify correlation

-  Libraries Used

Matplotlib: 
Core plotting library in Python
Provides full control over visualization

Seaborn: 
Built on Matplotlib
Provides attractive and advanced statistical plots

Pandas: 
Used for data manipulation and DataFrame creation

NumPy: 
Used for numerical operations (like mean calculation)

## KEY TERMS

DataFrame: Table-like data structure in Pandas

Marker: Symbol used to represent data points

Bins: Intervals in histogram

Legend: Explains colors/labels in graph

Grid: Background lines for better readability

Mean: Average value of dataset

Correlation: Relationship between two variables

*CONCLUSION:*

In this experiment, we successfully learned how to visualize data using different types of charts such as line charts, bar charts, histograms, and scatter plots. We used Matplotlib for basic plotting and Seaborn for advanced and visually appealing graphs.
We also understood how visual encoding techniques like color, position, and size help in representing data more effectively. These visualizations make it easier to analyze trends, compare values, and identify relationships in datasets.
Thus, data visualization plays a crucial role in transforming raw data into meaningful insights.
