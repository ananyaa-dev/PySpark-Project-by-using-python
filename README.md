# PySpark-Project-by-using-python
from pyspark.sql import SparkSession

# Create Spark session
spark = SparkSession.builder.appName("StudentData").getOrCreate()

# Data
data = [
    (1, "Anyaa", 85),
    (2, "Aera", 67),
    (3, "Anvi", 90),
    (4, "Gauri", 72),
    (5, "Manas", 60)
]

# Column names
columns = ["ID", "Name", "Marks"]

# Create DataFrame
df = spark.createDataFrame(data, columns)

# Display DataFrame
df.show()

# Filter condition
filtered_df = df.filter(df.Marks > 70)

filtered_df.show()

selected_df = df.select("Name", "Marks")

selected_df.show()

# New dataset with Course
data2 = [
    (1, "Anyaa", "BBA"),
    (2, "Aera", "BCA"),
    (3, "Gauri", "BBA"),
    (4, "Manas", "BCA"),
    (5, "Anvi", "BBA")
]

columns2 = ["ID", "Name", "Course"]

df2 = spark.createDataFrame(data2, columns2)

# GroupBy and count
grouped_df = df2.groupBy("Course").count()

grouped_df.show()

