# Product-Price-Search-program-34

prices = [20, 50, 100, 200, 500]  # Sorted
target_price = 100

index = binary_search(prices, target_price)
if index != -1:
    print(f"Product with price {target_price} found at index {index}")
else:
    print(f"Product with price {target_price} not found")



    Product with price 100 found at index 2
