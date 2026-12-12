
#!/bin/bash

count_files() {
    find . -maxdepth 1 -type f | wc -l
}

files_count=$(count_files)

echo "Welcome to the Guessing Game!"
echo "How many files are in the current directory?"

guess=-1

while [ "$guess" -ne "$files_count" ]; do
    read -r -p "Enter your guess: " guess

    if ! [[ "$guess" =~ ^[0-9]+$ ]]; then
        echo "Please enter a valid positive number."
        guess=-1
    elif [ "$guess" -lt "$files_count" ]; then
        echo "Your guess is too low. Try again."
    elif [ "$guess" -gt "$files_count" ]; then
        echo "Your guess is too high. Try again."
    else
        echo "Congratulations! You guessed correctly!"
    fi
done
