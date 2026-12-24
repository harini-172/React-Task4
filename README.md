# React-Task4
App.jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [question, setQuestion] = useState(
    "Which programming language do you prefer?"
  );

  const [options, setOptions] = useState([
    { name: "Python", votes: 0 },
    { name: "Java", votes: 0 },
    { name: "JavaScript", votes: 0 },
    { name: "C++", votes: 0 }
  ]);

  const [selected, setSelected] = useState("");
  const [voted, setVoted] = useState(false);

  const totalVotes = options.reduce(
    (total, option) => total + option.votes,
    0
  );

  const handleVote = () => {
    if (!selected || voted) return;

    setOptions(
      options.map((option) =>
        option.name === selected
          ? { ...option, votes: option.votes + 1 }
          : option
      )
    );

    setVoted(true);
  };

  const handleReset = () => {
    setOptions(options.map((option) => ({
      ...option,
      votes: 0
    })));

    setSelected("");
    setVoted(false);
  };

  return (
    <div className="app">
      <div className="poll-card">

        <div className="header">
          <span className="live">● LIVE POLL</span>
          <h1>Classroom Connect</h1>
          <p>Make your voice count!</p>
        </div>

        <div className="poll-content">
          <h2>{question}</h2>
          <p className="subtitle">
            Choose your favourite option below
          </p>

          <div className="options">
            {options.map((option, index) => {
              const percentage =
                totalVotes === 0
                  ? 0
                  : Math.round(
                      (option.votes / totalVotes) * 100
                    );

              return (
                <div
                  className={`option ${
                    selected === option.name ? "selected" : ""
                  }`}
                  key={option.name}
                  onClick={() => !voted && setSelected(option.name)}
                >
                  <div className="option-top">
                    <span>{option.name}</span>
                    <span>{percentage}%</span>
                  </div>

                  <div className="progress">
                    <div
                      className="progress-fill"
                      style={{ width: `${percentage}%` }}
                    ></div>
                  </div>

                  <small>{option.votes} votes</small>
                </div>
              );
            })}
          </div>

          {!voted ? (
            <button
              className="vote-btn"
              onClick={handleVote}
              disabled={!selected}
            >
              Submit My Vote →
            </button>
          ) : (
            <div className="success">
              ✓ Your vote has been submitted!
            </div>
          )}

          <div className="footer">
            <span>👥 {totalVotes} Total Votes</span>
            <button className="reset-btn" onClick={handleReset}>
              Reset Poll
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}

export default App;
App.css

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #141e46, #4b2c83, #8e44ad);
  min-height: 100vh;
}

.app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 30px 15px;
}

.poll-card {
  width: 100%;
  max-width: 530px;
  background: white;
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.header {
  background: linear-gradient(120deg, #6542c1, #a044d1);
  color: white;
  text-align: center;
  padding: 35px 20px;
}

.live {
  display: inline-block;
  background: rgba(255,255,255,0.2);
  padding: 7px 15px;
  border-radius: 20px;
  font-size: 12px;
  letter-spacing: 1px;
  margin-bottom: 15px;
}

.header h1 {
  font-size: 29px;
  margin-bottom: 8px;
}

.header p {
  color: #eee1ff;
}

.poll-content {
  padding: 30px;
}

.poll-content h2 {
  color: #25234a;
  font-size: 22px;
  margin-bottom: 10px;
}

.subtitle {
  color: #888;
  margin-bottom: 25px;
  font-size: 14px;
}

.option {
  border: 2px solid #ece9f5;
  border-radius: 14px;
  padding: 15px;
  margin-bottom: 14px;
  cursor: pointer;
  transition: 0.3s;
}

.option:hover {
  border-color: #9361d7;
  transform: translateY(-2px);
}

.option.selected {
  border-color: #8247c7;
  background: #f7f1ff;
}

.option-top {
  display: flex;
  justify-content: space-between;
  font-weight: 600;
  color: #30254d;
  margin-bottom: 12px;
}

.progress {
  height: 9px;
  background: #eeeaf5;
  border-radius: 20px;
  overflow: hidden;
  margin-bottom: 8px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #7144ca, #c06ce4);
  border-radius: 20px;
  transition: width 0.5s ease;
}

.option small {
  color: #999;
}

.vote-btn {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(120deg, #7144ca, #a044d1);
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 10px;
  transition: 0.3s;
}

.vote-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px #d7c2f5;
}

.vote-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success {
  text-align: center;
  background: #e7f9ee;
  color: #168344;
  padding: 15px;
  border-radius: 12px;
  margin-top: 10px;
  font-weight: 600;
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 25px;
  padding-top: 18px;
  border-top: 1px solid #eee;
  color: #777;
  font-size: 13px;
}

.reset-btn {
  border: none;
  background: #f1eaff;
  color: #7042b7;
  padding: 9px 14px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
}

@media (max-width: 480px) {
  .poll-content {
    padding: 20px;
  }

  .header h1 {
    font-size: 24px;
  }
}
