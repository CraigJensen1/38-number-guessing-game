# Lesson: 38: Number Guessing Game

Cheat concern: medium

## Estimated time

~50 minutes

## Goal

Write a C# number guessing game that says too high or too low and counts the tries.

## Concepts

Random, while loops, int.Parse(), if / else if / else, and a counter.

## Instructions (step by step)

Lesson: Number Guessing Game. The student writes a C# number guessing game that says too high or too low and counts the tries.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. The secret. The student makes a random number from 1 to 100. For testing, print it, and take that line out at the end.
3. One guess. The student asks for one guess and says too high, too low or correct. Get this right before adding a loop. A yellow warning about a possible null value after Console.ReadLine is fine for now.
4. Repeat. New idea for many students: a while loop repeats as long as its condition is true. Show the countdown example. Ask what must be true for the game to go on. do while is fine too.
5. Count. A counter starts at 0 before the loop and goes up once for each guess. The last message shows it.
6. Test it. Have the student play with the secret visible: guess too high, too low, then right, and count along. Ask what a clever first guess is. Words stop the program: catching them as in assignment 29 is welcome but not needed.
7. Explain it. Ask the student, in their own words, what makes the loop stop, and why the secret is picked before the loop.

Common mistakes: making a new secret inside the loop, reading the guess only once so the loop never ends, too high and too low swapped, counting only wrong guesses, declaring the guess inside the loop and using it in the condition.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Resilience**: Keep going when a loop does not stop or stops too early: change one thing, run it again, and compare. (the skill: Persist through difficulty, manage one's emotional responses under pressure, and adjust when circumstances change.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Pick a secret number**
   Student must show: The program picks one random number from 1 to 100 before the game starts.
3. **Judge one guess**
   Student must show: The program reads a guess and says too high, too low or correct.
4. **Repeat until correct**
   Student must show: A loop keeps asking until the guess is right, and the secret stays the same during the game.
5. **Count the tries**
   Student must show: The last message shows the number of tries, the right guess included, and the student checked it while playing.
6. **Explain it**
   Student must show: The student explains in their own words what makes the loop stop, and why the secret is picked before the loop.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 40 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 35 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 25 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A loop that runs while something is true

```csharp
int fuel = 3;
while (fuel > 0)
{
    Console.WriteLine("Fuel left: " + fuel);
    fuel--;
}
Console.WriteLine("Empty");
```

### Not knowing how many rounds

```csharp
Random dice = new Random();
int roll = 0;
int rounds = 0;
while (roll != 6)
{ roll = dice.Next(1, 7); rounds++; }
Console.WriteLine("A six after " + rounds + " rolls");
```

### Less, more or equal

```csharp
int weight = 23;
if (weight > 23)
    Console.WriteLine("Over the limit");
else if (weight < 23)
    Console.WriteLine("Room left");
else
    Console.WriteLine("Exactly at the limit");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
