Welcome to the Tic-Tac-Toe-Project wiki!


* Step 1: Write a function that can print out a board. Set up your board as a list, where each index 1-9 corresponds with a number on a number pad, so you get a 3 by 3 board representation

from IPython.display import clear_output

def display_board(test_board):
    clear_output()
    print('   |   |  ')
    print(' '+test_board[7]+' '+'|'+' '+test_board[8]+' '+'|'+' '+test_board[9])
    print('   |   |  ')
    print('------------')
    print('   |   |  ')
    print(' '+test_board[4]+' '+'|'+' '+test_board[5]+' '+'|'+' '+test_board[6])
    print('   |   |  ')
    print('------------')
    print(' '+test_board[1]+' '+'|'+' '+test_board[2]+' '+'|'+' '+test_board[3])
    print('   |   |  ')

* Step 2: Write a function that can take in a player input and assign their marker as 'X' or 'O'. Think about using while loops to continually ask until you get a correct answer.


def player_input():
    
    marker = ''
    
    while (marker != 'X' and marker != 'O'):
        
        marker = input('type marker as X or O: ').upper()
        print(marker)
    if marker == 'X':
        global player1 = 'X'
        global player2 = 'O'
        
        return player1,player2
            
    else:
        global player1 = 'O'
        global player2 = 'X'
        return player1,player2

* Step 3: Write a function that takes in the board list object, a marker ('X' or 'O'), and a desired position (number 1-9) and assigns it to the board.


def place_marker(board, marker, position):
    
    #position = int(input())
    
    board[position] = marker
    
    return board


* Step 4: Write a function that takes in a board and a mark (X or O) and then checks to see if that mark has won.


def win_check(board, mark):
    
    return ((board[1]==mark and board[2]==mark and board[3]==mark) or
    (board[4]==mark and board[5]==mark and board[6]==mark) or
    (board[7]==mark and board[8]==mark and board[9]==mark) or
    (board[1]==mark and board[4]==mark and board[7]==mark) or
    (board[2]==mark and board[5]==mark and board[8]==mark) or
    (board[3]==mark and board[6]==mark and board[9]==mark) or
    (board[1]==mark and board[5]==mark and board[9]==mark) or
    (board[3]==mark and board[5]==mark and board[7]==mark))


* Step 5: Write a function that uses the random module to randomly decide which player goes first. You may want to lookup random.randint() Return a string of which player went first.


import random

def choose_first():
    r = random.randint(1,2)
    if r == 1:
        return("Player1 goes first")
    else:
        return("Player2 goes first")


* Step 6: Write a function that returns a boolean indicating whether a space on the board is freely available


def space_check(board, position):
    print('inside space check')
    print('board',board)
    print('position',position)
    print('boardposition Value',board[position])
    if board[position] == ' ':
        print('inside space check - If')
        return True


* Step 7: Write a function that checks if the board is full and returns a boolean value. True if full, False otherwise.


def full_board_check(board):
    
    for i in range(1,10):
        if not space_check(board, i):
            return True
        else:
            return False


* Step 8: Write a function that asks for a player's next position (as a number 1-9) and then uses the function from step 6 to check if it's a free position. If it is, then return the position for later use


def player_choice(board):
    print('inside player_choice')
    global position #scope of the variable in the function will be global now
    position = int(input("Please enter the next position (1-9): "))
    print(position)
    print('boolean: ',space_check(board, position))
    while not space_check(board, position): #or position not in [1,2,3,4,5,6,7,8,9]:
        #print('inside boolean: ',space_check(board, position))
        position = int(input("Please enter the next position (1-9): "))
        print('inside player_choice - Position: ',position)
    return position


* Step 9: Write a function that asks the player if they want to play again and returns a boolean True if they do want to play again.


def replay():
    global reply #scope of the variable in the function will be global now
    reply = input("Do you want to play again;type Yes or No: ")
    if reply == 'Yes':
        return True
    else:
        return False


* Step 10: Here comes the hard part! Use while loops and the functions you've made to run the game!


print('Welcome to Tic Tac Toe!')
from IPython.display import clear_output
import random

while True:
    board = [' ']*10
    player1,player2 = player_input()#returns Markers
    turn = choose_first()
    input1 = input("Are you ready? Enter Yes!:")
    if input1 == 'Yes':
        game_on = True
    else:
        game_on = False
        print('Player is not ready')
        break
    while game_on:
        if turn == "Player1 goes first":
            print('Player1')
            display_board(board)
            player_choice(board)#returns position <----------------------------
            mark = player1
            place_marker(board, mark, position)
            display_board(board)
            if win_check(board, mark):
                display_board(board)
                print('Congratulations!You have won the game ')
                game_on = False       
            else:
                turn = "Player2 goes first" 
        else:
            print('player 2')
            display_board(board)
            player_choice(board)      # <-------------------------------------------
            mark = player2
            place_marker(board, mark, position)
            display_board(board)
            if win_check(board, mark):
                display_board(board)
                print('Congratulations!You have won the game ')
                game_on = False 
            else:
                turn = "Player1 goes first"
                
    if not replay():
        
        break