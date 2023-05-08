# Calculate missing rate for each column
missing_rates = [(1 - (my_data.filter(col(col_name).isNotNull()).count() / my_data.count())) for col_name in col_list]

# Calculate mean for each column
means = [round(my_data.select(mean(col_name)).collect()[0][0], 2) for col_name in col_list]

# Print results
for i in range(len(col_list)):
    print("Missing rate for column", col_list[i], "is", round(missing_rates[i], 2))
    print("Mean for column", col_list[i], "is", means[i])


SELECT A.*, B.*
FROM TableA A
LEFT JOIN (
  SELECT ID, date, ROW_NUMBER() OVER (PARTITION BY ID ORDER BY date DESC) AS row_num
  FROM TableB
) latestB ON A.ID = latestB.ID AND latestB.row_num = 1
LEFT JOIN TableB B ON latestB.ID = B.ID AND latestB.date = B.date


from pyspark.sql.functions import desc, row_number
from pyspark.sql.window import Window

# Assuming your DataFrame is called "df" and has columns "ID", "date", and other columns

# Define the window specification
w = Window.partitionBy("ID").orderBy(desc("date"))

# Define the row number column
df = df.withColumn("row_num", row_number().over(w))

# Select the latest row for each ID
df_latest = df.filter(df.row_num == 1).drop("row_num")