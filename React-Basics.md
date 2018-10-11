## Tic Tac Toe Example
This example shows the basics of React in the form of a simple tic tac toe game. The game will demonstrate how the components of React work together to form an interactive app that is able to store data within the component state. The game consists of three different components, two of which are used as presentational and one to hold the data within the state. The first React component that we will look at is the Tic Tac Toe Game container that holds much of the game logic and state.
## Game Container
This React component is the parent container that holds the game's state and rules.

### [```containers/TicTacToeGame.js```](https://github.com/ppak10/Full-Stack-Notes/blob/master/flask-javascript/src/containers/TicTacToeGame.js)
```jsx
import React, { Component } from 'react';
import TicTacToeBoard from '../components/TicTacToeBoard';

class TicTacToeGame extends Component {                                    
  constructor(props){                                                      
    super(props);                                                               
    this.state = {                 
      history: [{                
        squares: Array(9).fill(null),    
      }],
      stepNumber: 0,     
      xIsNext: true,   
    }
  }

  handleClick(i){                                                             
    const history = this.state.history.slice(0, this.state.stepNumber + 1);   
    const current = history[history.length - 1];        
    const squares = current.squares.slice();          
    if (this.calculateWinner(squares) || squares[i]){
      return;                                        
    }
    squares[i] = this.state.xIsNext ? 'X' : 'O';            
    this.setState({                                            
      history: history.concat([{                                  
        squares: squares,                                      
      }]),
      stepNumber: history.length,                                  
      xIsNext: !this.state.xIsNext,                                             
    });
  }

  jumpTo(step){                                                               
    this.setState({                                                           
      stepNumber: step,                                                        
      xIsNext: (step % 2) === 0,                                              
    });
  }

  calculateWinner(squares) {                                                    
    const lines = [                                                           
      [0, 1, 2],                                                            
      [3, 4, 5],                                                              
      [6, 7, 8],                                                                
      [0, 3, 6],                                                               
      [1, 4, 7],                                                               
      [2, 5, 8],                                                                
      [0, 4, 8],                                                                
      [2, 4, 6],                                                                
    ];
    for (let i = 0; i < lines.length; i++){                                     
      const [a, b, c] = lines[i];                                               
      if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) 
      {                                                                         
        return squares[a];                                                      
      }
    }
    return null;
  }

  render() {
    const history = this.state.history;
    const current = history[this.state.stepNumber];
    const winner = this.calculateWinner(current.squares);

    const moves = history.map((step, move) => {
      const desc = move ?                                                       
        'Go to move #' + move :                                                 
        'Go to game start';                                                     
      return(                                                                   
        <li key = { move }>
          <button className = "btn btn-info" onClick = {
            () => this.jumpTo(move)
          }>
            { desc }
          </button>
        </li>
      );
    });

    let status;if (winner) {
      status = 'Winner: ' + winner;} else {
      status = 'Current Turn: ' + (this.state.xIsNext ? 'X' : 'O');
    }

    return (
      <div className = "game">
        <div className = "game-board">
          <TicTacToeBoard
            squares = { current.squares }
            onClick = { (i) => this.handleClick(i)  }
          />
        </div>
        <div className = "game-info">
          <div>{ status }</div>
          <ol>{ moves }</ol>
        </div>
      </div>
    )
  }
}
export default TicTacToeGame                                                   
```
## Board Component
This component here takes in props in order to display the corresponding square components onto the game board.

### [```components/TicTacToeBoard/index.js```](https://github.com/ppak10/Full-Stack-Notes/blob/master/flask-javascript/src/components/TicTacToeBoard/index.js)
```jsx
import React from 'react';
import PropTypes from 'prop-types'
import Square from '../TicTacToeSquare';

const TicTacToeBoard = ({ squares, onClick }) => (
  <div>
    <div className = "board-row">
      <Square value = { squares[0] } onClick = { () => onClick(0) }/>
      <Square value = { squares[1] } onClick = { () => onClick(1) }/>
      <Square value = { squares[2] } onClick = { () => onClick(2) }/>
    </div>
    <div className = "board-row">
      <Square value = { squares[3] } onClick = { () => onClick(3) }/>
      <Square value = { squares[4] } onClick = { () => onClick(4) }/>
      <Square value = { squares[5] } onClick = { () => onClick(5) }/>
    </div>
    <div className = "board-row">
      <Square value = { squares[6] } onClick = { () => onClick(6) }/>
      <Square value = { squares[7] } onClick = { () => onClick(7) }/>
      <Square value = { squares[8] } onClick = { () => onClick(8) }/>
    </div>
  </div>
)

TicTacToeBoard.propTypes = { 
  squares: PropTypes.array.isRequired,                                          
  onClick: PropTypes.func.isRequired,
}
export default TicTacToeBoard
```
## Square Component

### [```components/TicTacToeSquare/index.js```](https://github.com/ppak10/Full-Stack-Notes/blob/master/flask-javascript/src/components/TicTacToeSquare/index.js)
```jsx
import React from 'react'
import PropTypes from 'prop-types'

const TicTacToeSquare = ({ value, onClick }) => (
  <button className = "square btn btn-outline-secondary" onClick = {
    () => onClick()
  }>
    { value }
  </button>
);

TicTacToeSquare.propTypes = {
  value: PropTypes.number.isRequired,
}

export default TicTacToeSquare
```
## References
1. [React Tutorial](https://reactjs.org/tutorial/tutorial.html)