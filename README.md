# daily-health-check-in
My first Python project: a daily health check-in app
name = input("What is your name? ")
sleep = int(input("How many hours did you sleep? "))
water = int(input("How many glasses of water did you drink? "))
steps = int(input("How many steps did you walk? "))

# Daily goals
sleep_goal = 8
water_goal = 8
steps_goal = 10000

# Do the maths
water_left = water_goal - water
steps_percent = steps * 100 / steps_goal

# Count the score
score = 0
if sleep >= sleep_goal:
    score = score + 1
if water >= water_goal:
    score = score + 1
if steps >= steps_goal:
    score = score + 1

# Print the report
print("--- " + name + "'s Health Check-In ---")

if sleep >= sleep_goal:
    print("Sleep: " + str(sleep) + " hours (goal met!)")
else:
    print("Sleep: " + str(sleep) + " hours (try for " + str(sleep_goal) + ")")

if water >= water_goal:
    print("Water: " + str(water) + " glasses (goal met!)")
else:
    print("Water: " + str(water) + " glasses (" + str(water_left) + " more to go)")

print("Steps: " + str(steps) + " (" + str(steps_percent) + "% of your goal)")
print("Score: " + str(score) + " out of 3")

# Give a tip
if score == 3:
    print("Tip: Amazing, keep it up!")
elif sleep < sleep_goal:
    print("Tip: Try going to bed a little earlier.")
elif steps < steps_goal:
    print("Tip: Try a short walk after dinner.")
else:
    print("Tip: Keep a water bottle near you.")
