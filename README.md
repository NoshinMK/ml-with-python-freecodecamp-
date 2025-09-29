import random

def player(prev_play, opponent_history=[]):
    if prev_play:
        opponent_history.append(prev_play)

    # First move: pick randomly
    if not opponent_history:
        return random.choice(["R", "P", "S"])

    # --- Strategy 1: Detect cycles (like Quincy bot) ---
    # If opponent repeats a sequence, predict the next move
    sequence_length = 3
    if len(opponent_history) >= sequence_length:
        recent_pattern = opponent_history[-sequence_length:]
        for i in range(len(opponent_history) - sequence_length):
            if opponent_history[i:i+sequence_length] == recent_pattern:
                if i + sequence_length < len(opponent_history):
                    predicted = opponent_history[i + sequence_length]
                    return counter_move(predicted)

    # --- Strategy 2: Frequency Analysis (against Mrugesh-like bots) ---
    counts = { "R": opponent_history.count("R"),
               "P": opponent_history.count("P"),
               "S": opponent_history.count("S") }

    most_common = max(counts, key=counts.get)
    return counter_move(most_common)


def counter_move(move):
    """Returns the move that beats the given move."""
    if move == "R":
        return "P"
    elif move == "P":
        return "S"
    else:  # move == "S"
        return "R"
from RPS_game import play, quincy, mrugesh, abbey, kris
from RPS import player

print(play(player, quincy, 1000))
print(play(player, mrugesh, 1000))
print(play(player, abbey, 1000))
print(play(player, kris, 1000))
