## Summary
[1. Revision History](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#1-revision-history)   
[2. Introduction](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#2-introduction)   
[3. Game View](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#3-game-view)   
[4. History](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#4-history)   
[5. Gameplay](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#5-gameplay)   
[6. Pieces detailing](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#6-pieces-detailing) <br>
[7. Game World](https://github.com/fgaTactics/tecprog2017.1/wiki/Game-Design-Document#7-game-world)   


   
## 1. Revision History


## 2. Introduction   
This document aims to describe the details of "FGA Tactics", as its basics mechanics, rules, objectives and environment.      

## 3. Game View   

### 3.1 Game Logline

FGA Tactics is a board game with based-turned strategy RPG elements.

### 3.2 Description

The game takes place in a university, where two players are leaders of student armies. The players choose their pieces according to a graduation course of the college.
After positioning the armies, the players start a turn-based battle to eliminate all opposing pieces, attacking or protecting themselves in every turn. 

## 4. History

Unce upon a time, at a university located in the Cerrado Village, the college matters registration process was kinda messy. It was hard times, the class shortage made the students increasingly violent. Therefore, each university course began to cluster like a clan, until the university was totally divided. 
To bring an end to the war, the clan leaders proposed a final tournament, where two clans, each time, fought. The winner gets the maximum priority in the classes.

## 5. Gameplay

### 5.1 Description

Each match has a pre-game phase, where the player choose the army that will fight by (Aerospace Engineering, Automotive Engineering, Eletronic Engineering, Energy Engineering and Software Engineering). After this choice, the first player positions half of its pieces, respecting the rules of maximum pieces quantity. Then the second player arranges all of its warriors. Lastly, the first player finishes the positioning of the last half of his pieces. When both players are ready, the board is showed.

### 5.2 Controls    

The controls are performed through mouse clicks. The players can define the initial positioning of their pieces according to the strategy, and move them in agreement with their interest and space availability.
        

### 5.3 Rules

When starting a match, the player chooses which courses it will battle for (Software, Aerospace, Energy, Eletronic or Automotive).
Then, the player prepares a 10-piece deck (mandatory) from all 15 pieces available (6 specific, 9 generic).

**Deck Elaboration:**
Each player alternately positions its pieces (following the rules described in 5.1), on the 8x10 spaces board.
_Initial Positioning Area:_ 3 columns for each player.


During each turn, the player can perform ONE of TWO possible actions:

* _Walking_: 
A piece can only be moved in a straight line according to the maximum number of houses defined for that piece.
If the piece, finished its movement, reaches an enemy, it can immediatly attack it. 

* _Attacking_:
If a piece range reaches an enemy, it can perform an attack.
It will cause damage to the enemy piece, in proportion to the involved pieces status.

### 5.4 Combat Rules

Each piece has a mininum and a maximum attack values. When attacking an enemy piece, the damage will be a random value within the minimum and maximum attack values. If the damage is 0, it is considered that the attacker missed the attack. 

Every piece, when attacked, has a  defense percentage value that will, proportionally, reduce the damage suffered.

The players have, each, 120 seconds to make their actions.

### 5.5 Victory Condition
The first leader to defeat all enemy army, wins.

## 6. Pieces Detailing
All pieces of the game will have the following basic status:
- Health
- Atack
- Range (in squares)
- Defense (in percentage)
- Amount of movement (in squares)
- Penality
- Hability

### 6.1 - Description of common pieces
Each player will choose a unique major course that provides pieces with specific abilities. However, three common pieces will be available to both players. Being them:
- Freshman: This piece does not have any specific hability. Attacks only nearby enemies with their fists and is able to walk medium distances to reach the college.
- Engeneer: The progress on the common body disciplines of the course changed some warriors freshman in engineers, confused in the decision of their course, still attend showcase disciplines. They are capable to calculate trajectories and attack at distance their opponents with a medium damage thanks to their study of physics and calculus. However many hours of study to conclude three periods, reduced their movements in comparison to the freshman.
- Professor: Experienced for their big classrooms, the professors are influential pieces that can hit in various enemys with a good sildeshow and dark rooms, they can cause somnolence in a few adversary pieces. They walk short distances between classrooms but cause big direct damage (principally to the IRA) and medium damage in area.
    
### 6.2 - Description of Aerospace Engineering pieces
     
- Propulsion expert: Says the legend that are few those who reach this level of knowledge in this field. Some even say that those students moves like the light and travel great distances quickly. This piece haves great amount of movement and is somewhat resistent.

- _Cerrado_ Elephant: They are boys who chosen dedicate their lifes for a single porpose of building airplanes each time better and faster. This piece attacks trhowing aircraft models through long distances.

- Satellite projector: This is a very distinct and prepared group, these Chantaísm followers have unusual skills like their complex calculus and their italian fluency (requirement to enter at the group). They can launch rockets that put satellites in orbit, mapping any area of the planet. The informations obtained can be passed to other student who have his vision camp enlarged, allowing this student to walk long distances. This piece can give a buff  of attack range to another piece, this buff remains while the piece is alive and can only be active in a unique piece.


### 6.3 - Description of Automotive Engineering pieces
- Structural Designer: These witty and very creative warriors have precise abilities to design vehicle structures. A structural designer can help his allies improving their mobility. This piece has a low attack, a good mobility and can give a mobility bonus to thir allies.

- Baja Pilot: They are audacious racers that attract everyone's attention with their helmets and fireproof overalls, although they can't use their cars in the campus. This piece has low mobility and attack, high defense and health. Besides that, the Baja Pilot forces the near enemy pieces to attack only him _(taunt)_. 

- The Great Welder: This warior never had his indentity reveled because of his welding mask, that has never been removed. Some believe that he use it to hide a big scar caused by an accident with battery acid, others claim that is just because a huge acne problem. This piece has high health and defense, medium attack and medium/low mobility.


### 6.4 - Description of Electronic Engineering pieces

- VHDL Programmer: He is a newcomer in the _cerrado_. Excited with the opportunity to learn the techniques of circuit assembly in protoboards, he came across the VHDL black magic, until today even dominated by teachers. After mastering this great challenge, he became capable of use that magic to fire long attacks. This piece has medium attack, defense, health and a low mobility.

- Biomedic: This piece has a low attack and  medium health, defense and mobility, besides the ability of heal his allies (Heals 10% of health) 

- Arduino enthusiast: A real master of Arduino connexions. His wireless modules and electric attacks enables him to attack any enemy that is in the attack range of his allies. This piece has a medium attack (Since it depends on other pieces range), medium/high health, but has a low mobility, due to his heavy backpack full with equipaments.

- Entusiasta de Arduino: Um verdadeiro mestre das conexões via arduino. Com seus módulos wireless e ataques elétricos esta peça é capaz de atacar qualquer alvo que esteja no alcance de outra peça aliada. Seus ataques tem dano médio (já que depende do range de outras peças), sua vida é média-alta, mas tem mobilidade reduzida pelo peso da sua mochila de equipamentos e a falta de tomadas (vários roteadores e power banks).

### 6.5 - Description of Energy Engineering pieces
- Biogamense: After a traumatic experience with a certain discipline, this group of students was possessed by the spirit of Enaisoj, who only believes in the good of the environment and hates humans. This spirit gives strong powers to them, but to possess this power one must pay a high price. This piece attacks from afar, has high attack, low defense, average life and medium mobility.

- Trainee at Itaipu: After returning from the internship in Itaipú, this student was faced with the impossibility of enrolling in the TCC (thanks to the Matricula Web). Combining the skills acquired at the stage to the rage of MW, it causes powerful electrical damages, in addition to being able to cause a blackout in all the opposing team. This piece has the ability to cause a blackout on the opposing team (Making him lose a round
)*.

- Employee of the Matriz: Specialist in solar panels and active participant of the MEJ. A medium piece in status, but can raise its solar plate and strengthen the whole team with extra energy, giving attack, movement and defense bonuses for all the allied pieces.


_* This ability can only be used once per match._

### 6.6 - Descrição das peças de Engenharia de Software
    
- Estagiário do CPD: Novato na arte de código, mas especialista em redes. Seu tempo trabalhando na manutenção do caos da internet da FGA tornou este jovem um perito em Firewalls. Nenhuma informação mal intencionada é capaz de passar pelo olhar deste jovem. A segurança de toda a equipe é aumentada quando esta peça está em campo. Seus status são baixos, mas possui alta defesa lógica.

- Testemunhas de Javá: Alguns jovens sobreviventes do clã de Vandovisk ainda espalham a palavra da tribo russa devota de um conhecido paradigma. São guerreiros que passaram todo um semestre treinando rigorosamente (principalmente quanto à formatos de arquivos compactados). Isso permitiu que dominassem os princípios básicos da Orientação a Objetos em Java. Possui fortes ataques a distância, mas seu alcance é médio, sofrendo penalidades de dano a longas distâncias. Seu movimento médio e tem vida média.   

- Maratonista de TEP: Guerreiros do mais alto escalão de Software. São jovens com habilidades e inteligência inimagináveis, todos treinados pelo Grande Sábio dos Cerrados. Esses guerreiros são conhecidos por sua grande agilidade em solucionar problemas aparentemente impossíveis utilizando técnicas precisas. Por onde passam deixam balões das suas soluções, peças aliadas que pegarem os balões são curadas, os inimigos ficam confusos com o nível do código, perdendo vida no processo. Capazes de correr grandes distancias, os maratonistas causam pouco dano e curto alcance, porém, tem uma vida média.

## 7. Game World
The deadly battles are disputed in a inhospitable and uninhabited local (because so does not hurt the population): The FGA.
Three maps will be available to set the fights, each one with a unique design. Each map will have random obstacles appearing at the combat area.

### 7.1 Universitary Restaurant
The Universitary Restaurant presents everything that is expected of a restaurant: tables, horse skulls, savage animals and fires around.

### 7.2 Professors Building (UED)
At the UED is where the technological arsenal of FGA is concentrated, how can it be observed by the crashed cars at the entrance. In here are located laboratories, tools and all types of engeneering trinket. The map also contains the cleaning helpers, always willing to give you a wash (even before you ask!) with their buckets. 

### 7.3 Students Building (UAC)
At the end we have the UAC. Divided between matches of truco, monitories of calculus and exorbitant prices at de obelisco, the map is a division by himself.