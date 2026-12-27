# AI-Prac6
Data Visualization Basics


import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.plot(x, y)
plt.title("Line Graph")
plt.xlabel("X")
plt.ylabel("Y")
plt.show()

import matplotlib.pyplot as plt

subjects = ["Python", "Java", "C#", "C++"]
marks = [85, 75, 90, 80]

plt.bar(subjects, marks)
plt.title("Bar Graph")
plt.xlabel("Subjects")
plt.ylabel("Marks")
plt.show()

import matplotlib.pyplot as plt

subjects = ["Python", "Java", "C#", "C++"]
marks = [85, 75, 90, 80]

plt.barh(subjects, marks)
plt.title("Horizontal Bar Graph")
plt.xlabel("Marks")
plt.ylabel("Subjects")
plt.show()

import matplotlib.pyplot as plt

labels = ["Python", "Java", "C#", "C++"]
values = [30, 25, 25, 20]

plt.pie(values, labels=labels, autopct="%1.1f%%")
plt.title("Pie Chart")
plt.show()

import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 15, 20, 25, 30]

plt.scatter(x, y)
plt.title("Scatter Plot")
plt.xlabel("X")
plt.ylabel("Y")
plt.show()

import matplotlib.pyplot as plt

marks = [45, 50, 55, 60, 65, 70, 72, 75, 80, 85, 90]

plt.boxplot(marks)
plt.title("Box Plot")
plt.ylabel("Marks")
plt.show()

import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.fill_between(x, y)
plt.plot(x, y)
plt.title("Area Graph")
plt.xlabel("X")
plt.ylabel("Y")
plt.show()

import matplotlib.pyplot as plt

days = [1, 2, 3, 4, 5]
python = [2, 3, 4, 3, 5]
java = [3, 2, 3, 4, 2]

plt.stackplot(days, python, java, labels=["Python", "Java"])
plt.title("Stack Plot")
plt.xlabel("Days")
plt.ylabel("Hours")
plt.legend()
plt.show()
