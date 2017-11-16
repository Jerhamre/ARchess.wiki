Current architecture

Our idea for architecture so far is a bit like the following, this might change during the project.

Players should be able to play against each other anywhere in the world. When joining a game you will see the chessboard. To show the chessboard you will have to find an horizontal area like a table. Where Ar core is able to find an anchor point.

To achieve this we will use Ar core to find an anchor point for the chess board. When Ar core have found an anchor point we will place our full chess board as a "single object" which been rendered through OpenGL. To start of you will write your moves like E2 > E4, in later stages you might be able to move the pieces by clicking at them. All moves is sent to our minimal backend server which keeps the current game state and enforces chess logics in all moves. If the move is valid, state is updated and is sent to both players to rerender the chess table.

Initial state of chessboard on server:  
col0 = ['WR', 'WP', '.', '.', '.', '.', 'BP', 'BR']  
col1 = ['WN', 'WP', '.', '.', '.', '.', 'BP', 'BN']  
col2 = ['WB', 'WP', '.', '.', '.', '.', 'BP', 'BB']  
col3 = ['WQ', 'WP', '.', '.', '.', '.', 'BP', 'BQ']  
col4 = ['WK', 'WP', '.', '.', '.', '.', 'BP', 'BK']  
col5 = ['WB', 'WP', '.', '.', '.', '.', 'BP', 'BB']  
col6 = ['WN', 'WP', '.', '.', '.', '.', 'BP', 'BN']  
col7 = ['WR', 'WP', '.', '.', '.', '.', 'BP', 'BR']  
chessBoard = [col0, col1, col2, col3, col4, col5, col6, col7]

To reach a minimal working solution as fast as possible we choose to simply render both chess table and pieces as a single object and at a new move we re render this object instead of just moving a piece. The reason for this is because we think it will be hard to find anchor points for all pieces. Just finding one anchor point and placing the board on is probably way easier. 

