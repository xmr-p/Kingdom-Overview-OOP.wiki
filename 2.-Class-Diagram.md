## Written Description
### Classes and Attributes

1. **Kingdom**
   - `String name`
   - `String flag`
   - `String location`
   - `String currency`
   - `List<Decree> decrees`
   - `List<Kingdom> alliedKingdoms`

2. **Person (abstract)**
   - `String firstName`
   - `String paternalSurname`
   - `String maternalSurname`
   - `char gender`
   - `HealthState healthState`
   - `Kingdom kingdom`
   - `double fortune`
   - `boolean royalBlood`
   - `boolean darknessInside`
   - `Occupation occupation`
   - Methods:
     - `abstract void payTaxes()`
     - `abstract void betrayKingdom()`

3. **King (extends Person)**
   - `String secret`
   - Methods:
     - `void banish(String fullName)`
     - `void makeDecree(String decreeText)`

4. **UpperClass (abstract, extends Person)**
   - `int voteValue`
   - `boolean hasEducation`

5. **Noble (extends UpperClass)**
   - Methods:
     - `void commandLowerClass(Person person)`

6. **Baron (extends UpperClass)**
   - Methods:
     - `void commandLowerClass(Person person)`

7. **Duke (extends UpperClass)**
   - Methods:
     - `void commandLowerClass(Person person)`

8. **Count (extends UpperClass)**
   - Methods:
     - `void commandLowerClass(Person person)`

9. **LowerClass (abstract, extends Person)**
   - `boolean bowToKing`

10. **Villager (extends LowerClass)**
    - `UpperClass boss`
    - Methods:
      - `void useTool(Tool tool)`

11. **Artist (abstract, extends LowerClass)**
    - Methods:
      - `abstract void entertain()`

12. **Jester (extends Artist)**
    - `List<String> jokes`
    - Methods:
      - `void tellJoke()`

13. **Musician (extends Artist)**
    - `List<Instrument> instruments`
    - Methods:
      - `void playInstrument()`

14. **RoyalGuard (extends LowerClass)**
    - `double combatCapacity`
    - Methods:
      - `void guardDuty()`

15. **Squire (extends LowerClass)**
    - Methods:
      - `void assistKnight()`

### Interfaces

1. **Weapon**
   - Methods:
     - `void attack()`

2. **Tool**
   - Methods:
     - `void use()`

3. **Instrument**
   - Methods:
     - `void play()`

### Enumerations

1. **HealthState**
   - `HEALTHY`
   - `PLAGUED`

2. **Occupation**
   - `KING`
   - `NOBLE`
   - `BARON`
   - `DUKE`
   - `COUNT`
   - `VILLAGER`
   - `JESTER`
   - `MUSICIAN`
   - `ROYAL_GUARD`
   - `SQUIRE`

## Image

TODO: Attach finished Diagram here.