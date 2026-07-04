food_menu=input("Enter You're Food Preference (Supicy,Sweet,Fast Food,Drink) : ")

food={"Supicy":["Biryani","Chicken Karahi"],"Sweet":["Cake", "Ice Cream"],"Fast Food":["Burger", "Pizza"],"Drink":["Mango Shake", "Margarita" ]}

print("\nRecommended Items are :\n")
for f in food.get(food_menu,[]):
  print(f"You're Choice is : {f}")
