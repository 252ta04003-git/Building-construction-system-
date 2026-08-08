# ==========================================
#     BUILDING CONSTRUCTION MANAGEMENT
# ==========================================

buildings = []

while True:
    print("\n===================================")
    print("   BUILDING CONSTRUCTION SYSTEM")
    print("===================================")
    print("1. Add Building")
    print("2. View Buildings")
    print("3. Calculate Total Cost")
    print("4. Exit")

    choice = input("\nEnter your choice: ")

    if choice == "1":
        name = input("Enter building name: ")
        
        try:
            floors = int(input("Enter number of floors: "))
            area = float(input("Enter area per floor (sq.ft): "))
            cost = float(input("Enter construction cost per sq.ft: "))

            total_area = floors * area
            total_cost = total_area * cost

            building = {
                "name": name,
                "floors": floors,
                "area": total_area,
                "cost": total_cost
            }

            buildings.append(building)

            print("\n✅ Building added successfully!")
            print("Total Area:", total_area, "sq.ft")
            print("Estimated Cost: ₹", total_cost)

        except ValueError:
            print("❌ Please enter valid numbers.")

    elif choice == "2":
        print("\n========== BUILDINGS ==========")

        if not buildings:
            print("No buildings added.")
        else:
            for i, building in enumerate(buildings, 1):
                print(f"\nBuilding {i}: {building['name']}")
                print("Floors:", building["floors"])
                print("Total Area:", building["area"], "sq.ft")
                print("Estimated Cost: ₹", building["cost"])

    elif choice == "3":
        total = sum(building["cost"] for building in buildings)
        print("\n💰 Total Estimated Construction Cost: ₹", total)

    elif choice == "4":
        print("\nThank you for using Building Construction System!")
        break

    else:
        print("\n❌ Invalid choice. Please try again.")
