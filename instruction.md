Ctreate a  calcuoator app for kill team damage calculation.

The app should have the following features:

- Calculate for shooting attack
    Shooting process:
    1. Attacker roll (A) d6 and get (A) numbers. Any number equal or greater than BS  but smaller than 6 is a normal attack hit and any number 6 is a critical attack hit.
    2. Defender roll 3 d6 and get 3 numbers. Any number equal or greater than Defense but smaller than 6 is a normal defense hit and any number 6 is a critical defense hit.
    3. One normal defense hit can counter one attack hit, one critical defense hit can counter one critical attack hit and two normal defense hit can counter one critical hit. Defender will always choose to counter attack hit so that it takes less damage (see step 4 for damage).
    4. Any uncountered attack hit will cause damage to defender, normal attack hit will cause (ND), and critical attack hit will cause (CD) damages.
    5. If the damage caused to defender is equal or larger than defender's wounds, the defender is dead. 
    
    - Attacker Input:
        - Attacks(A): Integer, Basic
        - BS(BS): Integer, Basic
        - Normal Damage(ND): Integer, Basic
        - Critical Damage(CD): Integer, Basic
        - Devastating Damage(DD): Integer, Plugin
        - Piercing/AP(P/AP): Integer, Plugin
        - Piercing Crits/Px(PC/Px): Integer, Plugin
        - Rerooll: Integer, Plugin
        - Lethal: Integer, Plugin
        - Rending: Boolean, Plugin
        - Servere: Boolean, Plugin
        - Accurate: Integer, Plugin
    
    - Target Input:
        - Defense(D): Integer, Basic
        - Wounds(W): Integer, Basic
        - Save(SV): Integer, Basic
        - Autosave(ASV): Integer, Basic
        - Obscured: Boolean, Plugin
    
    - Output:
        - (Test) Probability of attacker's hit for any dice;
        - (Test) Probability of defender's hit for any dice;
        - A map of probabilities of {defender taking x damage : its probility}
        - Probability of defender being dead;


- Calculate for fighting attack

