# transit_system.py
# A simple transit system simulator for CTA zones and stations.
# Author: [Your Name] - Developed for CTA client brief.

import sys

# Constants for fare calculation (based on assumed brief: flat rate per zone + base fee)
BASE_FARE = 2.50
ZONE_FARE = 1.00

# Data structure: Dictionary of zones with lists of stations
zones = {
    1: ["Downtown", "Loop", "River North"],
    2: ["Lincoln Park", "Wrigleyville", "Andersonville"],
    3: ["Uptown", "Edgewater", "Rogers Park"],
    4: ["Evanston", "Skokie", "Glenview"]
}

def display_zones():
    """Displays all zones and their stations."""
    print("Available Zones and Stations:")
    for zone, stations in zones.items():
        print(f"Zone {zone}: {', '.join(stations)}")
    print()

def validate_zone(zone_num):
    """Validates if the zone number is an integer and exists."""
    try:
        zone_num = int(zone_num)
        if zone_num not in zones:
            raise ValueError("Zone does not exist.")
        return zone_num
    except ValueError as e:
        print(f"Invalid input: {e}. Please enter a valid zone number (1-4).")
        return None

def validate_station(zone_num, station_name):
    """Validates if the station exists in the given zone."""
    if station_name not in zones[zone_num]:
        print(f"Station '{station_name}' not found in Zone {zone_num}.")
        return False
    return True

def calculate_fare(start_zone, end_zone):
    """Calculates fare based on zones traveled (simple linear model)."""
    zones_traveled = abs(end_zone - start_zone) + 1
    total_fare = BASE_FARE + (zones_traveled * ZONE_FARE)
    return round(total_fare, 2)

def simulate_trip():
    """Simulates a trip by prompting for start/end zones and stations, then calculating fare."""
    display_zones()
    
    # Get and validate start zone
    start_zone = None
    while start_zone is None:
        start_zone = validate_zone(input("Enter starting zone (1-4): "))
    
    # Get and validate start station
    start_station = input(f"Enter starting station from Zone {start_zone}: ").strip().title()
    while not validate_station(start_zone, start_station):
        start_station = input(f"Enter starting station from Zone {start_zone}: ").strip().title()
    
    # Get and validate end zone
    end_zone = None
    while end_zone is None:
        end_zone = validate_zone(input("Enter ending zone (1-4): "))
    
    # Get and validate end station
    end_station = input(f"Enter ending station from Zone {end_zone}: ").strip().title()
    while not validate_station(end_zone, end_station):
        end_station = input(f"Enter ending station from Zone {end_zone}: ").strip().title()
    
    # Calculate and display fare
    fare = calculate_fare(start_zone, end_zone)
    print(f"\nTrip Summary:")
    print(f"From: Zone {start_zone}, {start_station}")
    print(f"To: Zone {end_zone}, {end_station}")
    print(f"Total Fare: ${fare}")
    
    # Simulate purchase
    confirm = input("Confirm purchase? (y/n): ").strip().lower()
    if confirm == 'y':
        print("Purchase successful! Enjoy your trip.")
    else:
        print("Purchase cancelled.")

def main():
    """Main menu for the transit system."""
    while True:
        print("\nCTA Transit System Menu:")
        print("1. View Zones and Stations")
        print("2. Simulate a Trip")
        print("3. Exit")
        
        choice = input("Choose an option (1-3): ").strip()
        if choice == '1':
            display_zones()
        elif choice == '2':
            simulate_trip()
        elif choice == '3':
            print("Thank you for using CTA Transit System. Goodbye!")
            sys.exit()
        else:
            print("Invalid choice. Please select 1-3.")

if __name__ == "__main__":
    main()
