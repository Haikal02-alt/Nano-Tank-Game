1 Open nano 
  nano tank_battle.py

2 Paste this

import random

def draw_tank(name, hp):
    print(f"{name} Tank | HP: {hp}")

def battle():
    player_hp = 10
    enemy_hp = 10

    print("=== Nano Tank Battle ===")
    while player_hp > 0 and enemy_hp > 0:
        draw_tank("Player", player_hp)
        draw_tank("Enemy", enemy_hp)

        action = input("Fire (f) or Defend (d)? ").lower()

        if action == "f":
            damage = random.randint(1, 3)
            enemy_hp -= damage
            print(f"You hit enemy for {damage} damage!")
        elif action == "d":
            print("You brace for impact!")
        else:
            print("Invalid action!")

        # Enemy turn
        enemy_action = random.choice(["f", "d"])
        if enemy_action == "f":
            damage = random.randint(1, 3)
            if action == "d":
                damage -= 1  # reduce damage if defending
            player_hp -= max(damage, 0)
            print(f"Enemy hits you for {damage} damage!")
        else:
            print("Enemy defends!")

    if player_hp <= 0:
        print("💥 Your tank is destroyed! Game Over.")
    else:
        print("🔥 Enemy tank destroyed! You win!")

if __name__ == "__main__":
    battle()

Run The game python3 tank_battle.py
