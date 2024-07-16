### AIM:

Demonstrate mastery of the qualities of the object-oriented paradigm by modeling a problem of
a hypothetical scenario.

Integrate all the advantages of the object-oriented paradigm to solve a problem.

Design a graphical interface that displays a structured information display panel.

### INTRODUCTION:

In a Kingdom, there are different social classes, each individual has different characteristics and
rights, as in all monarchies. There is a single king who governs all those belonging
of the Kingdom, there are rules that must be respected, conditions that must be met and actions in
specific that can be done.

Using an object-oriented programming language (Java), a solution must be developed that
allows you to view the entire context that is described and allow you to interact with the data loaded into the
program.

The concepts that define the object-oriented paradigm must be correctly implemented to reach an 
efficient solution that maintains consistent logic.

The system must consider possible cases of redundancy to optimize the program, and wherever possible,
code should be reused.

### CHARACTERISTICS:

Demographic territories are kingdoms, each of them has a name, flag, location, currency,
decrees and allied kingdoms.

This particular Kingdom is subjected to extraordinary circumstances. People catch the plague
randomly, regardless of their social class, altering their state of health. In the
nights it is possible to observe those who have darkness in their being, revealing the werewolves and
witches. There is a sword buried in a stone that can only be removed by the legitimate king Arthur.

All members of the kingdom share common characteristics; first name, paternal surname, maternal surname,
gender, state of health, the kingdom to which they belong and their fortune, no matter how small it may be.
Each one can possess Royal Blood, which relates them in a familiar and direct way to the King. 

There's also people with darkness inside them, and depending on whether it is a man or a woman, at night they
become a werewolf or a witch respectively.

Everyone has a specific occupation, but depends on their social class and qualities. 

Everyone except the King must pay taxes, the upper class 15% and the lower class 30%. 

People who have the same paternal surname as the king may inherit the throne.

The King governs all beings who can be considered members of the kingdom. He has a secret
that he does not want to share with anyone and that 'he is afraid of mice'. He has the ability to
banish anyone from the kingdom, he only needs the full name. The current king usurped
the kingdom, the true king is a villager who bears his surname, has his blood, is called Arthur and is
his older brother.

Society is divided into two parts, the upper class and the lower class, within the first we find
to the nobles, barons, dukes and counts, all four have the same characteristics and possibilities,
the only difference is the value of their vote in the decisions of the kingdom, which is worth 5, 3, 2 and 1
respectively. Only the upper class has the right to education, therefore, it is necessary to denote it
as a relevant aspect in the identity of the members. The authority they have over society allows them to 
command people who are below their social class.

The bottom of the social pyramid corresponds to the lower class, they must bow to the king and
members of social classes superior to them. In this section are the villagers, jesters and
musicians. The villagers have a boss, which is some member of the upper class, they work incessantly, they have the
ability to use different tools. Within the lower class, there are two types of artists: musicians and jesters.
Jesters sometimes have a sense of humor and other times they don't, but they always have the ability to tell jokes. The
Musicians sometimes are tuned and sometimes don't, but they master a number of instruments. They know
by heart many songs and poems that they sing and narrate from time to time. The reason for being
artists is to entertain the public in one way or another, a little or a lot, but both have talent.

To protect the kingdom it is necessary to have brave people willing to take care of the weak.
Both the lower and upper class can belong to the body of soldiers, their social class will dictate
their position on the front lines and their daily tasks. The upper class has a greater combat capacity
that means he can use heavier weapons. Social inequality reflects a wage inequality (the lower class receives a lower salary).

### STRUCTURE:

The interface must contain two sections, in one it must be possible to see all the members of the
statically defined realm when compiling the program. The second part should show in detail
the data of the member of the kingdom that is selected.

The way you interact with the characters can
be global, but the functionalities must be limited to those who can perform them.

Display all of the characters, and instantiate at least: 1 king, 1 member for each category of
upper class and 2 members for each lower class category.

Every member of the kingdom must be contained
on a card. The instantiated characters must have the characteristics, sufficient in each case,
to be able to perform all the functionalities of the program.

Show on each card of the members of the kingdom, the instruments they play, tools they
they use or weapons that they can carry.

### FUNCTIONALITIES:

|FUNCTIONALITY | DESCRIPTION |
|--------------------------|-----------------------------------------------------|
| Betrayal to the kingdom | All members of the Kingdom can betray the Kingdom, but if they have royal blood they are granted a Pardon, otherwise they will be banished. |
| Banish from the kingdom | Eliminate – Destroy members of the Kingdom. Only the king can do it. |
| Unearth Sword | Consult the information of a member of the Kingdom and if he has the same last name as the King, has Royal blood and is called Arthur, he should have the ability to unearth the sword. |
| Taxes | Depending on the social class to which the members of the Kingdom belong, they must pay a different amount of taxes. Decrease the amount of money of the deductors and increase the wealth of the king. |
| Decree | The King has the ability to make decrees for the entire Kingdom. Use a data structure that allows decrees to be added dynamically. |
| Inherit the throne | Check the information of a member of the Kingdom and if he has the same surname as the King and has Royal blood, he should be able to inherit the throne. |
| Plague | Randomly select members from around the kingdom and alter their health status, showing that they contracted the plague. Show your contagion. |
| Darkness | Change the appearance of the interface to “dark mode” and reveal the members of the kingdom who are werewolves and witches. This interaction should turn the darkness on and off. |
| Share Registry | Print each action performed with the program. |
| Tell Joke | Jesters have a repertoire of jokes, telling one at random to entertain the audience. |
| Play Instrument | Play the sound of one of the instruments played by the musician at random. |

### CHARACTERS:

**King:**

- King

**Upper Class:**

- Noble
- Baron
- Duke
- Count

**Lower Class:**

- Villager
- Jester (Artist)
- Musician (Artist)
- Royal Guard
- Squire

### ITEMS:
- Musical instruments
- Weapons
- Tools
- Kingdoms

|CONDITIONS | DESCRIPTION |
|---------------------------|------------------------------------------------------|
| Army soldier position | Depending on whether the soldier is a villager or noble, he will have a different position on the battlefield. |
| Soldier combat capacity | Depending on whether the soldier is a villager or noble, he will have more or less strength to use different weapons. |
| Villager tool capacity | Depending on the age of the villager, he will be able to use different work tools. |
| Weapons | Each weapon will have a different weight. |
| Kingdom Attributes | The information should be displayed on the main page. |
| Character Differentiation | Depending on the category of members of the Kingdom, they must have different graphic representations that distinguish them from the rest. |
| Weapon Attack | Each weapon will have a different type of attack depending on its structure. They may be the following: slicing, hitting and burying. |
