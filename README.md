### EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
### DATE: 
### AIM: To implement Cluster and Visitor Segmentation for Navigation patterns in Python.
### Description:
<div align= "justify">Cluster visitor segmentation refers to the process of grouping or categorizing visitors to a website, 
  application, or physical location into distinct clusters or segments based on various characteristics or behaviors they exhibit. 
  This segmentation allows businesses or organizations to better understand their audience and tailor their strategies, marketing efforts, 
  or services to meet the specific needs and preferences of each cluster.</div>
  
### Procedure:
1) Read the CSV file: Use pd.read_csv to load the CSV file into a pandas DataFrame.
2) Define Age Groups by creating a dictionary containing age group conditions using Boolean conditions.
3) Segment Visitors by iterating through the dictionary and filter the visitors into respective age groups.
4) Visualize the result using matplotlib.

### Program:
```python
# Visitor segmentation based on characteristics

# Import required libraries
import pandas as pd
import matplotlib.pyplot as plt

# Read the CSV file
data = pd.read_csv("visitors.csv")

# Display the data
print("Visitor Data:")
print(data)

# Define age groups using Boolean conditions
age_groups = {
    "Young": data[data["Age"] < 25],
    "Adult": data[(data["Age"] >= 25) & (data["Age"] < 40)],
    "Senior": data[data["Age"] >= 40]
}

# Display visitors in each age group
print("\nVisitor Segmentation:")
for group, visitors in age_groups.items():
    print(f"\n{group}:")
    print(visitors)

# Create a list to store the number of visitors
visitor_counts = []

# Count visitors in each age group
for group in age_groups:
    visitor_counts.append(len(age_groups[group]))

# Define labels for the bar chart
age_group_labels = list(age_groups.keys())

# Display the counts
print("\nVisitor Counts:")
for label, count in zip(age_group_labels, visitor_counts):
    print(f"{label}: {count}")

```
### Output:

### Visualization:
```python


Output:

Visitor Data:

  Visitor_ID  Age
0         V1   18
1         V2   22
2         V3   27
3         V4   31
4         V5   35
5         V6   42
6         V7   48
7         V8   21
8         V9   29
9        V10   55


Visitor Segmentation:

Young:
  Visitor_ID  Age
0         V1   18
1         V2   22
7         V8   21

Adult:
  Visitor_ID  Age
2         V3   27
3         V4   31
4         V5   35
8         V9   29

Senior:
  Visitor_ID  Age
5         V6   42
6         V7   48
9        V10   55


Visitor Counts:
Young: 3
Adult: 4
Senior: 3

# Create a list to store counts of visitors in each age group
visitor_counts = []

# Count visitors in each age group
for group in age_groups:
    visitor_counts.append(len(age_groups[group]))

# Define age group labels and plot a bar chart
age_group_labels = list(age_groups.keys())

plt.figure(figsize=(8, 6))
plt.bar(age_group_labels, visitor_counts, color='skyblue')
plt.xlabel('Age Groups')
plt.ylabel('Number of Visitors')
plt.title('Visitor Distribution Across Age Groups')
plt.show()
```
### Output:

The bar chart displays the distribution of visitors across three age groups.

Young – 3 visitors

Adult – 4 visitors

Senior – 3 visitors
<img width="1166" height="843" alt="image" src="https://github.com/user-attachments/assets/cdf0fb7a-85e3-4849-8dbc-647f7e18e374" />

### Result:
Thus, visitor data was successfully read from the CSV file, segmented into Young, Adult and Senior age groups, the number of visitors in each group was calculated, and the visitor distribution was visualized using a bar chart.
