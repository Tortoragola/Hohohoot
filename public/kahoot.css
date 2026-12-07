:root{
  --purple:#46178f;--purple-dark:#33106b;--purple-light:#6c3bbd;
  --red:#e21b3c;--blue:#1368ce;--yellow:#d89e00;--green:#26890c;
  --ink:#333;--text-dim:#6b6b7b;--line:#e4e1ec;--bg-soft:#f2f2f2;
  --shape-red:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path fill='white' d='M50 8 96 90H4z'/></svg>");
  --shape-blue:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path fill='white' d='M50 4 96 50 50 96 4 50z'/></svg>");
  --shape-yellow:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><circle fill='white' cx='50' cy='50' r='46'/></svg>");
  --shape-green:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect fill='white' x='8' y='8' width='84' height='84' rx='6'/></svg>");
}
*{box-sizing:border-box;margin:0;padding:0}
html{min-height:100%}
body{font-family:'Montserrat',system-ui,sans-serif;font-weight:600;color:#fff;min-height:100vh;
  background:radial-gradient(circle at 15% 10%,var(--purple-light) 0,transparent 45%),radial-gradient(circle at 85% 90%,var(--purple-dark) 0,transparent 50%),var(--purple);
  background-attachment:fixed;transition:background-color .3s}
.hidden{display:none!important}
.text-center{text-align:center}
.mb-1{margin-bottom:.5rem}.mb-2{margin-bottom:1rem}.mt-2{margin-top:1rem}.mt-3{margin-top:1.5rem}
.container{max-width:960px;margin:0 auto;padding:1.25rem 1rem 3rem}

/* header */
.header{text-align:center;margin-bottom:1.25rem}
.header h1,h1{font-weight:900;letter-spacing:-.02em;font-size:2rem;color:#fff}
.header h1 span{color:#fff}
.home-link{display:inline-block;color:rgba(255,255,255,.75);text-decoration:none;font-size:.85rem;margin-bottom:.5rem}
.home-link:hover{color:#fff}
.subtitle{color:rgba(255,255,255,.85);font-weight:600}

/* cards */
.card{background:#fff;color:var(--ink);border-radius:8px;padding:1.5rem;box-shadow:0 4px 0 rgba(0,0,0,.2)}
.card-title{font-size:1.4rem;font-weight:800;margin-bottom:1.1rem}
#question-screen.card,#submitted-screen.card,#result-screen.card{background:transparent;box-shadow:none;padding:0;color:#fff}

/* forms */
.form-group{margin-bottom:1rem}
.form-label{display:block;font-size:.85rem;font-weight:700;margin-bottom:.35rem;color:var(--ink)}
.form-input,textarea.form-input{width:100%;padding:.8rem .9rem;border:2px solid #bdbdbd;border-radius:4px;font:inherit;font-weight:700;color:var(--ink);background:#fff;outline:none}
.form-input:focus{border-color:var(--blue);box-shadow:0 0 0 3px rgba(19,104,206,.25)}
textarea.form-input{min-height:80px;resize:vertical}
.form-hint,.password-hint{font-size:.78rem;color:var(--text-dim);margin-top:.3rem;font-weight:500}
.error-message,.success-message{padding:.7rem .9rem;border-radius:4px;font-size:.9rem;margin:.75rem 0;font-weight:700}
.error-message{background:#fde8ec;color:#b3122d}
.success-message{background:#e4f4de;color:#1b6406}
.divider{text-align:center;color:var(--text-dim);margin:1rem 0;font-size:.85rem}

/* buttons */
.btn{display:inline-block;padding:.85rem 1.25rem;border:0;border-radius:4px;font:inherit;font-weight:800;font-size:1rem;color:#fff;background:var(--ink);cursor:pointer;text-decoration:none;text-align:center;box-shadow:0 4px 0 rgba(0,0,0,.3);transition:transform .08s,box-shadow .08s}
.btn:hover:not(:disabled){filter:brightness(1.12)}
.btn:active:not(:disabled){transform:translateY(3px);box-shadow:0 1px 0 rgba(0,0,0,.3)}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn:focus-visible,.answer-btn:focus-visible{outline:3px solid #fff;outline-offset:2px}
.btn-primary{background:var(--ink)}
.btn-success{background:var(--green)}
.btn-danger{background:var(--red)}
.btn-ghost{background:#fff;color:var(--ink);border:2px solid #bdbdbd;box-shadow:0 4px 0 #bdbdbd}
.btn-full{width:100%}
.btn-group{display:flex;gap:.75rem;flex-wrap:wrap;margin-top:1rem}
.btn-group .btn{flex:1;min-width:140px}

/* index */
.button-container{display:flex;flex-direction:column;gap:1rem}
.role-button{display:flex;align-items:center;justify-content:space-between;gap:1rem;padding:1.1rem 1.25rem;background:#fff;color:var(--ink);text-decoration:none;border-radius:8px;text-align:left;box-shadow:0 5px 0 rgba(0,0,0,.25);transition:transform .08s,box-shadow .08s}
.role-button:hover{transform:translateY(2px);box-shadow:0 3px 0 rgba(0,0,0,.25)}
.role-button-content{display:flex;align-items:center;gap:1rem}
.role-icon{width:52px;height:52px;border-radius:8px;display:grid;place-items:center;font-size:1.6rem;background:var(--blue)}
.role-icon.player{background:var(--red)}
.role-title{font-weight:800;font-size:1.1rem}
.role-description{font-size:.85rem;color:var(--text-dim);font-weight:500}
.role-arrow{font-size:1.4rem;font-weight:800}

/* auth */
.tabs{display:flex;margin-bottom:1.25rem;border-bottom:3px solid var(--line)}
.tab{flex:1;padding:.7rem;background:none;border:0;font:inherit;font-weight:800;color:var(--text-dim);cursor:pointer;border-bottom:3px solid transparent;margin-bottom:-3px}
.tab.active{color:var(--purple);border-bottom-color:var(--purple)}
.user-info,.login-prompt{display:flex;align-items:center;justify-content:space-between;gap:.75rem;flex-wrap:wrap;background:rgba(0,0,0,.25);border-radius:8px;padding:.7rem 1rem;margin-bottom:1rem;font-size:.9rem}
.logout-btn,.login-prompt-btn{background:#fff;color:var(--ink);border:0;border-radius:4px;padding:.45rem .9rem;font:inherit;font-weight:800;font-size:.85rem;cursor:pointer;text-decoration:none}

/* host: quiz selection */
.quiz-section{margin-bottom:1rem}
.quiz-section-title{font-weight:800;margin-bottom:.5rem}
.quizzes-list{display:flex;flex-direction:column;gap:.5rem}
.quiz-item{display:flex;align-items:center;justify-content:space-between;gap:1rem;padding:.9rem 1rem;border:2px solid var(--line);border-radius:6px;cursor:pointer;transition:border-color .1s,background .1s}
.quiz-item:hover{border-color:var(--purple);background:#f7f3fd}
.quiz-item-title{font-weight:800}
.quiz-item-meta{font-size:.8rem;color:var(--text-dim);font-weight:500}
.quiz-item-arrow{font-weight:800;color:var(--purple)}

/* host: quiz creation */
.radio-group{display:flex;flex-direction:column;gap:.4rem}
.radio-option{display:flex;align-items:center;gap:.5rem;font-weight:600}
.questions-scroll{max-height:60vh;overflow-y:auto;padding-right:.25rem}
.question-form{position:relative;background:var(--bg-soft);border-radius:6px;padding:1rem;margin-bottom:1rem}
.question-form h3{font-size:1rem;font-weight:800;margin-bottom:.6rem}
.remove-btn{position:absolute;top:.6rem;right:.6rem;border:0;background:var(--red);color:#fff;width:28px;height:28px;border-radius:4px;cursor:pointer;font-weight:800}
.answer-grid{display:grid;grid-template-columns:1fr 1fr;gap:.5rem}
.answer-option{display:flex;align-items:center;gap:.5rem;padding:.4rem .5rem;border-radius:4px}
.answer-option input[type=text]{flex:1;min-width:0;border:0;background:rgba(255,255,255,.95);border-radius:3px;padding:.5rem;font:inherit;font-weight:700;color:var(--ink)}
.answer-option input[type=radio]{width:20px;height:20px;accent-color:#fff}
.red{background:var(--red)}.blue{background:var(--blue)}.yellow{background:var(--yellow)}.green{background:var(--green)}
.red{--shape:var(--shape-red)}.blue{--shape:var(--shape-blue)}.yellow{--shape:var(--shape-yellow)}.green{--shape:var(--shape-green)}
@media(max-width:560px){.answer-grid{grid-template-columns:1fr}}

/* lobby */
.pin-display{text-align:center;background:#fff;border-radius:8px;padding:1rem 1.5rem;margin-bottom:1rem;box-shadow:0 4px 0 rgba(0,0,0,.15)}
.pin-label{font-weight:700;color:var(--text-dim);font-size:1rem}
.pin-number{font-size:clamp(2.5rem,10vw,4.5rem);font-weight:900;letter-spacing:.08em;color:var(--ink);line-height:1.1}
.player-count{text-align:center;font-weight:800;margin-bottom:.75rem}
.players-grid{display:flex;flex-wrap:wrap;justify-content:center;gap:.5rem;margin-bottom:1.25rem;min-height:2.5rem}
.player-chip{background:var(--purple);color:#fff;font-weight:800;padding:.45rem .9rem;border-radius:4px}

/* countdown */
.countdown-overlay{position:fixed;inset:0;z-index:100;display:grid;place-items:center;background:var(--purple)}
.countdown-number{font-size:clamp(8rem,30vw,16rem);font-weight:900;color:#fff}
@keyframes countdownFadeIn{from{transform:scale(1.6);opacity:0}to{transform:scale(1);opacity:1}}
.question-screen-fade{animation:fade .3s ease-out}
@keyframes fade{from{opacity:0}to{opacity:1}}

/* question (host + player) */
.question-status,.question-info{text-align:center;font-weight:800;margin-bottom:.5rem;color:rgba(255,255,255,.9)}
.answer-count{display:inline-block;background:rgba(0,0,0,.3);padding:.35rem .9rem;border-radius:999px;font-size:.9rem;font-weight:800;margin-bottom:.75rem}
#question-screen>.answer-count{display:table;margin:0 auto .75rem}
.timer-container,.timer-display{display:flex;align-items:center;gap:1rem;margin-bottom:1rem}
.timer-text,.timer-number{flex:none;width:68px;height:68px;border-radius:50%;display:grid;place-items:center;background:var(--purple-dark);border:4px solid #fff;font-size:1.8rem;font-weight:900;color:#fff;transition:background .3s}
.timer-text.warning,.timer-number.warning{background:var(--yellow)}
.timer-text.danger,.timer-number.danger{background:var(--red)}
.timer-bar{flex:1;height:14px;background:rgba(0,0,0,.3);border-radius:999px;overflow:hidden}
.timer-bar-fill{height:100%;background:#fff;border-radius:999px;transition:width 1s linear}
.question-text,.player-question{background:#fff;color:var(--ink);border-radius:8px;padding:1.25rem 1.5rem;text-align:center;font-weight:800;font-size:clamp(1.2rem,3.5vw,2rem);margin-bottom:1rem;box-shadow:0 4px 0 rgba(0,0,0,.2)}
.player-question{font-size:1.1rem;padding:.8rem 1rem}

.answers-display,.answers-grid{display:grid;grid-template-columns:1fr 1fr;gap:.75rem}
.answer-box,.answer-btn{position:relative;display:flex;align-items:center;gap:.9rem;border:0;border-radius:6px;color:#fff;font:inherit;font-weight:800;text-align:left;box-shadow:0 5px 0 rgba(0,0,0,.28);overflow-wrap:anywhere}
.answer-box{min-height:96px;padding:1rem 1.1rem;font-size:clamp(1rem,2.6vw,1.6rem)}
.answer-box::before,.answer-btn::before{content:"";flex:none;width:clamp(30px,5vw,44px);height:clamp(30px,5vw,44px);background:var(--shape) center/contain no-repeat}
.answer-box.correct{box-shadow:0 0 0 5px #fff,0 5px 0 5px rgba(0,0,0,.28)}
.answer-box.correct::after{content:"✓";margin-left:auto;font-size:2rem}
.answers-display:has(.correct) .answer-box:not(.correct){opacity:.35}

/* player answer tiles: shape on top, answer text below */
.answers-grid{gap:.75rem}
.answer-btn{flex-direction:column;justify-content:center;text-align:center;min-height:min(30vh,190px);padding:.9rem .6rem;font-size:clamp(.95rem,4vw,1.25rem);cursor:pointer}
.answer-btn::before{width:clamp(34px,10vw,56px);height:clamp(34px,10vw,56px)}
.answer-btn.shapes-only::before{width:clamp(56px,18vw,96px);height:clamp(56px,18vw,96px)}
.answer-btn:active:not(:disabled){transform:translateY(4px);box-shadow:0 1px 0 rgba(0,0,0,.28)}
.answer-btn:disabled{cursor:default}
.answer-btn:disabled:not(.selected){opacity:.45}
.answer-btn.selected{box-shadow:0 0 0 4px #fff}

/* player screens */
.player-info{text-align:center;margin-bottom:1.25rem}
.player-nickname{font-size:1.8rem;font-weight:900}
.player-pin{color:var(--text-dim);font-weight:700}
.status-message{text-align:center;font-size:1.2rem;font-weight:800;line-height:1.5}
#waiting-screen .status-message{color:var(--ink)}
.status-message .emoji{display:block;font-size:3rem;margin-bottom:.5rem}
#submitted-screen .status-message{padding:3rem 0}
.status-message .answer-count{margin-top:1rem}
.result-display{text-align:center;padding:2.5rem 0}
.result-emoji{font-size:5rem}
.result-text{font-size:2.5rem;font-weight:900;margin:.5rem 0}
.result-score{display:inline-block;background:rgba(0,0,0,.3);padding:.5rem 1.2rem;border-radius:4px;font-weight:800;margin:.5rem 0}
.result-rank{font-weight:800;font-size:1.1rem}
body:has(#result-screen:not(.hidden) .result-text.correct){background:var(--green)}
body:has(#result-screen:not(.hidden) .result-text.incorrect){background:var(--red)}
body:has(#result-screen:not(.hidden) .result-text.timeout){background:var(--blue)}

/* leaderboards */
.leaderboard-title{text-align:center;font-size:1.8rem;font-weight:900;margin-bottom:1rem}
#results-screen.card,#final-screen.card{background:transparent;box-shadow:none;padding:0;color:#fff}
.leaderboard-item{display:flex;align-items:center;gap:1rem;background:#fff;color:var(--ink);border-radius:6px;padding:.8rem 1.1rem;margin-bottom:.5rem;box-shadow:0 3px 0 rgba(0,0,0,.2)}
.leaderboard-rank{flex:none;width:34px;height:34px;border-radius:50%;display:grid;place-items:center;background:var(--bg-soft);font-weight:900}
.leaderboard-item:nth-child(1) .leaderboard-rank{background:#ffd54a}
.leaderboard-item:nth-child(2) .leaderboard-rank{background:#cfd8dc}
.leaderboard-item:nth-child(3) .leaderboard-rank{background:#e0a46c}
.leaderboard-name{flex:1;font-weight:800;min-width:0;overflow:hidden;text-overflow:ellipsis}
.leaderboard-name.you{color:var(--purple)}
.leaderboard-score{font-weight:900;font-size:1.1rem}

@media(max-width:560px){
  .answers-display{grid-template-columns:1fr}
  .answer-box{min-height:72px}
  .container{padding:1rem .75rem 2rem}
}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}

/* small extras */
.mb-3{margin-bottom:1.5rem}
.quiz-item-content{flex:1;min-width:0}
.user-email{font-weight:800}
.login-prompt-text{font-weight:700}
