# CIS567-integrated-lab-1
This is for my Week 5 Assignment! 
start_int = int(input())
end_int = int(input())

if end_int < start_int:
    print("Second integer can't be less than the first.")
else:
    current_value = start_int
    while current_value <= end_int:
        print(current_value, end=" ")
        current_value += 5
    print() # For the final newline
