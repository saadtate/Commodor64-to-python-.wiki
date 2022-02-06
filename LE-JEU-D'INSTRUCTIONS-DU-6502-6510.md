**# ### LE JEU D'INSTRUCTIONS DU 6502/6510**

![cpu](https://upload.wikimedia.org/wikipedia/commons/thumb/4/44/MOS6502.svg/306px-MOS6502.svg.png)
***





Le microprocesseur 6502 peut exécuter 151 instructions. Il y a 56 types d’instructions différentes qui peuvent être utiliser avec au moins un des 13 modes d’addressage valide. L'instruction ROR n'était pas disponible sur les microprocesseurs MC650x d'avant Juin 1976. Le 6510 est une variante du microprocesseur 6502 de chez Rockwell avec un port d'entrées-sorties en plus. Ce port se contrôle grâce à deux adresses en page zéro. L'adresse 0000 s'appelle le registre de direction, son rôle est de renseigner le 6510 sur la direction à donner aux bits contenus dans le registre d'entrées/sorties situé à l'adresse 0001. Il existe des instructions non documenté par le constructeur, qui sont parfois utilisés (documentation prochainement sur le site). Ce microprocesseur 8 bits effectue le stockage dans le mode "Little Endian", les mots de 16 bits sont stocké dans l'ordre "octet de poids faible", puis "octet de poids fort".

* 1. Abréviations
* 1. A		Accumulateur
* 1. ADR	Adresse
* 1. ADH	partie haute de Adresse (ADR Hight)
* 1. ADL	partie basse de Adresse (ADR Low)
* 1. APZ	Adresse en Page Zéro
* 1. DEP	Déplacement signé (= ADR - PC)
* 1. DON	Donnée
* 1. M	Mémoire spécifiée
* 1. Mi	bit i de la mémoire M
* 1. SR	Registre d'état du microprocesseur
* 1. (Processor Status Register)
* 1. Parfois nommé registre P
* 1. PC	Compteur ordinal (Program Counter)
* 1. PCH	partie haute de PC (PC Hight)
* 1. PCL	partie basse de PC (PC Low)
* 1. PILE	Contenu du sommet de pile
* 1. Q	Accumulateur ou mémoire
* 1. SP	Pointeur de pile (Stack Pointer)
* 1. Parfois nommé registre S
* 1. X	Registre d'index X
* 1. Y	Registre d'index Y
* 1. Indicateurs
* 1. b	Break
* 1. c	Retenue
* 1. d	Mode Décimal
* 1. i	Inhibition Interruption
* 1. n	Signe
* 1. v	Débordement
* 1. z	Zéro


* 1. Actions
* 1. [ ]	Pas d'action
* 1. ∼	Changement
* 1. 1	Mis à 1
* 1. 0	Mis à 0


* 1. Notations
* 1. $	Indique un nombre Hexadécimal
* 1. %	Indique un nombre Binaire

* 1. Opérateurs
* 1. ¬	Non Logique (¬c ≡ c )
* 1. ∧	Et Logique
* 1. ∨	Ou Logique
* 1. ⊕	Ou Exclusif
* 1. ←	Prend la valeur (affectation)
* 1. ( )	Contenu de
* 1. •	+1 cycle s'il y a branchement
* 1. +	+1 cycle si l'addition de l'index ou le branchement entraîne le franchissement d'une frontière de page

* 1. Liste Alphabétique des Instructions
* 1. ADC	- ADd with Carry
* 1. AND	- AND
* 1. ASL	- Arithmetic Shift Left
* 1. BCC	- Branch on Carry
* 1. BCS	- Branch on Carry Set
* 1. BEQ	- Branch on EQual
* 1. BIT	- BIt Test
* 1. BMI	- Branch on MInus
* 1. BNE	- Branch if Not Equal
* 1. BPL	- Branch if PLus
* 1. BRK	- BReak
* 1. BVC	- Branch on oVerflow Clear
* 1. BVS	- Branch on oVerflow Set
* 1. CLC	- CLear Carry
* 1. CLD	- CLear Decimal mode
* 1. CLI	- CLear Interrupt inhibit flag
* 1. CLV	- CLear oVerflow flag
* 1. CMP	- CoMPare accumulator
* 1. CPX	- ComPare X register
* 1. CPY	- ComPare Y register
* 1. DEC	- DECrement memory
* 1. DEX	- DEcrement X register
* 1. DEY	- DEcrement Y register
* 1. EOR	- Exclusive OR
* 1. INC	- INCrement mémory
* 1. INX	- INcrement X register
* 1. INY	- INcrement Y register
* 1. JMP	- JuMP
* 1. JSR	- Jump to SubRoutine
* 1. LDA	- LoaD Accumulateur
* 1. LDX	- LoaD X register
* 1. LDY	- LoaD Y register
* 1. LSR	- Logical Shift Right
* 1. NOP	- No OPeration
* 1. ORA	- OR Accumulator
* 1. PHA	- PusH Accumulator
* 1. PHP	- PusH Processor status register
* 1. PLA	- PulL Accumulator
* 1. PLP	- PulL P register
* 1. ROL	- ROtate Left
* 1. ROR	- ROtate Right
* 1. RTI	- ReTurn from Interrupt
* 1. RTS	- ReTurn from Subroutine
* 1. SBC	- SuBtract with Carry
* 1. SEC	- SEt Carry
* 1. SED	- SEt Decimal mode
* 1. SEI	- SEt Interrupt inhibit flag
* 1. STA	- STore Accumulator
* 1. STX	- STore X register
* 1. STY	- STore Y register
* 1. TAX	- Transfer A to X
* 1. TAY	- Transfer A to Y
* 1. TSX	- Transfer S to X
* 1. TXA	- Transfer X to A
* 1. TXS	- Transfer X to S
* 1. TYA	- Transfer Y to A
* 1. Liste par Type d'Instructions
* 1. NOP	Pas d'opération
* 1. * Instruction de Transfert
* 1. LDA	Chargement de l'accumulateur
* 1. STA	Rangement de l'accumulateur
* 1. LDX	Chargement de X
* 1. STX	Rangement de X
* 1. LDY	Chargement de Y
* 1. STY	Rangement de Y
* 1. TAX	Transfert de A dans X
* 1. TXA	Transfert de X dans A
* 1. TAY	Transfert de A dans Y
* 1. TYA	Transfert de Y dans A
* 1. TSX	Transfert de SP dans X
* 1. * Instruction de Pile
* 1. modifiant SP
* 1. TXS	Transfert de X dans SP
* 1. PHA	Empiler A
* 1. PHP	Empiler P
* 1. PLA	Dépiler vers A
* 1. PLP	Dépiler vers SR
* 1. * Instruction Arithmétique
* 1. INC	Incrémentation mémoire
* 1. DEC	Décrémentation mémoire
* 1. INX	Incrémentation de X
* 1. DEX	Décrémentation de X
* 1. INY	Incrémentation de Y
* 1. DEY	Décrémentation de Y
* 1. ADC	Addition avec retenue
* 1. SBC	Soustraction avec retenue
* 1. * Instruction de Rotation
* 1. ASL	Décalage a gauche
* 1. LSR	Décalage a droite
* 1. ROL	Rotation a gauche
* 1. ROR	Rotation a droite
* 1. * Instruction Logique
* 1. ORA	Ou inclusif
* 1. EOR	Ou exclusif
* 1. AND	Et logique
* 1. * Instruction du Registre d'Etat
* 1. pouvant modifier seulement SR
* 1.   - Instruction d'initialisation de SR
* 1. SEI	Inhibition des interruptions
* 1. CLI	Autorisation des interruptions
* 1. SED	Mise en mode décimal
* 1. CLD	Annulation du mode décimal
* 1. SEC	Mise a 1 de la retenue
* 1. CLC	Annulation de la retenue
* 1. CLV	Annulation de l'indicateur de débordement
* 1.   - Instruction de Test
* 1. BIT	Test de bits
* 1. CMP	Comparaison avec l'Accumulateur
* 1. CPX	Comparaison avec X
* 1. CPY	Comparaison avec Y
* 1. * Instruction de Saut
* 1. pouvant modifier le séquencement
* 1. BCC	Branchement si pas de retenue
* 1. BCS	Branchement si retenue
* 1. BEQ	Branchement si zéro
* 1. BMI	Branchement si négatif
* 1. BNE	Branchement si non égal
* 1. BPL	Branchement si positif ou nul
* 1. BVC	Branchement si pas de débordement
* 1. BVS	Branchement si débordement
* 1. JMP	Saut inconditionnel
* 1. JSR	Appel d'un sous-programme
* 1. RTS	Retour de sous-programme
* 1. BRK	Interruption logicielle
* 1. RTI	Retour d'interruption

**Liste des mode d'adressages**
Un mode d'adressage est un moyen d'accéder à un point de la mémoire donné ou, autrement dit, une adresse. Les instructions sont toutes codé avec un COP (Code Opérationnel) sur le premier octet qui est parfois suivie d'un opeacute;rande sur un ou deux octets. Les trois premiers modes d'adressage ne sont pas des moyens d'accès à proprement parler:

**Adressage Implicite :   [pas d'opérande]**
Les instructions ont uniquement un COP qui indique les registres qui sont utilisé. Les instructions qui utilise ce mode d'adressage ne peuvent donc utiliser que celui ci, mais elle ont l'avantage d'occuper seulement un octet de mémoire et de s'exécuter en cycle d'horloge.
Instruction d'initialisation de SR: CLC, CLD, CLI, CLV, SEC, SED, SEI
Instruction de Transfert de Registre: TAX, TXA, TAY, TYA, TSX
Instruction de Pile: TXS, PHP, PHA, PLA, PLP
Instruction Arithmétique sur X et Y: DEX, DEY, INX, INY
et aussi: NOP, BRK, RTI, RTS
Adressage Accumulateur :   A
Il ressemble à l'adressage implicite, mais n'agit que sur l'accumulateur, d'où le nom. Ce sont uniquement les instructions de rotation qui utilise ce mode d'adressage, car elle peuvent aussi utiliser quatre autre mode d'adressage.
Instruction de Rotation: ASL, LSR, ROL, ROR
**Adressage Immédiat :   #DON**
L'opérande est codé sur un octet, il contient une constante et non une adresse, ce qui est indiqué par le dièse (#).
Instruction de Transfert: LDA, LDX, LDY
Instruction Arithmétique: ADC, SBC
Instruction Logique: ORA, EOR, AND
Instruction de test: CMP, CPX, CPY
Adressage Direct (aussi appellé Absolu) :   ADR
L'opérande est codé sur deux octets, le premier contient la partie basse de l'adresse et le second la partie haute. L'adresse étant un nombre codé sur seize bits, on peut "balayer" toute la mémoire du C64 (soit 64 Ko, correspondant a 65536 octets).
Instruction de Transfert: LDA, STA, LDX, STX, LDY, STY
Instruction Arithmétique: INC, DEC, ADC, SBC
Instruction de Rotation: ASL, LSR, ROL, ROR
Instruction Logique: ORA, EOR, AND
Instruction de test: BIT, CMP, CPX, CPY
et aussi: JMP, JSR (pas d'adressage en Page Zéro pour ces instructions)
Adressage en Page Zéro :   APZ
Très proche de l'adressage direct, mais agit seulement sur la page zéro (la zone mémoire de 256 octets comprise entre les adresses 0000 et 00FF). L'opérande est donc codé sur un octet avec l'adresse de l'octet en Page Zéro. Le gros avantage de celui ci par rapport à l'adressage direct est un gain évident de place mémoire (un octets contre deux) ainsi qu'une diminution du temps d'exécution du programme.
Mêmes instructions que pour l'adressage Direct a part JMP et JSR
Adressage Direct Indexé :   ADR,X ou ADR,Y
C'est comme l'adressage direct auxquelles on ajoute un des deux registres d'index X ou Y.
Instruction de Transfert: LDA, STA, LDX (seulement avec Y), LDY (seulement avec X)
Instruction Arithmétique: ADC, SBC et INC, DEC (seulement avec X)
Instruction Logique: ORA, EOR, AND
Instruction de test: CMP
Instruction de Rotation: ASL, LSR, ROL, ROR (seulement avec X)
Adressage Direct Indexé en Page Zéro :   APZ,X ou APZ,Y
C'est comme l'adressage direct indexé mais avec un adressage en page zéro. On a aussi comme avantage le gain de place et de temps.
Mêmes instructions que pour l'adressage Direct indexé part X avec en plus STY qui existe dans ce mode.
Adressage Direct Indexé par Y en Page Zéro n'existe que pour les instructions LDX et STX.
Adressage Relatif :   ADR
Il est utilisé uniquement par les instructions de branchement conditionnel et c'est le seule mode qu'elles utilisent. Le déplacement étant codé sur un octet, il est donc limité à -128 et +127. Un déplacement nul correspondant à l'instruction suivante.
Instruction de Branchement: BCC, BCS, BEQ, BMI, BNE, BPL, BVC, BVS
Adressage Indirect :   (ADR)
Ce sont les parenthèses qui spécifient un adressage indirect. Avec ce mode, l'adresse effective est donnée par le contenu de l'adresse spécifiée dans l'opérande (sur deux octets).
La seule instruction qui utilise ce mode est JMP qui effectue des sauts inconditionnels.
Adressage Pré-Indexé Indirect :   (APZ,X)
L'adresse effective est donnée par le contenu de l'adresse calculer en ajoutant X a celle spécifiée dans l'opérande. Le contenu de X est additionné avant l'indirection.
Instruction de Transfert: LDA, STA
Instruction Arithmétique: ADC, SBC
Instruction Logique: ORA, EOR, AND
Instruction de test: CMP
**Adressage Post-Indexé Indirect :   (APZ),Y**
L'adresse effective est caculer en ajoutant Y au contenue de l'adresse spécifiée dans l'opérande. Le contenu de Y est additionné après l'indirection.
Mêmes instructions que pour l'adressage Pré-Indexé Indirect.
Nous venons de passer en revue les différents modes d'adressage du 6510, avec les deux modes pour le direct indexé (X et Y) et deux autres pour le direct indexé en page zéro (encore Y et X), on a en tout treize modes.