# Calculate missing rate for each column
missing_rates = [(1 - (my_data.filter(col(col_name).isNotNull()).count() / my_data.count())) for col_name in col_list]

# Calculate mean for each column
means = [round(my_data.select(mean(col_name)).collect()[0][0], 2) for col_name in col_list]

# Print results
for i in range(len(col_list)):
    print("Missing rate for column", col_list[i], "is", round(missing_rates[i], 2))
    print("Mean for column", col_list[i], "is", means[i])