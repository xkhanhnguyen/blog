---
layout: post
title:  "My 2026 Reading Journal"
date:   2026-12-22 14:30:00 -0500
categories: jekyll update
---

<style>
  .rj { --fic: #d9c3a0; --non: #c9928e; --manga: #93b3a0; --gold: #d8b465; }
  .rj-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: .75rem; margin: 1.5rem 0; }
  .rj-card { background: rgba(255,255,255,.04); border: 1px solid var(--border-color); border-radius: 10px; padding: .8rem 1rem; }
  .rj-card b { display: block; font-size: 1.9rem; line-height: 1.1; color: var(--heading-color); font-weight: 600; }
  .rj-card span { font-size: .78rem; opacity: .7; }
  .rj-shelf { margin: 1.25rem 0 .5rem; }
  .rj-month { display: flex; align-items: flex-end; gap: .6rem; padding-top: .35rem; border-bottom: 3px solid rgba(255,255,255,.12); }
  .rj-label, .rj-num { flex: none; font-size: .8rem; opacity: .7; padding-bottom: .2rem; }
  .rj-label { width: 2.2rem; }
  .rj-num { margin-left: auto; font-variant-numeric: tabular-nums; }
  .rj-books { display: flex; align-items: flex-end; gap: 2px; flex-wrap: wrap; }
  .rj-books i { width: 9px; border-radius: 2px 2px 0 0; cursor: help; transition: transform .15s; box-shadow: inset -2px 0 rgba(0,0,0,.18), inset 0 6px 0 -3px rgba(255,255,255,.18); }
  .rj-books i:hover { transform: translateY(-5px); }
  .rj .fic { background: var(--fic); } .rj .non { background: var(--non); } .rj .manga { background: var(--manga); }
  .rj-legend { font-size: .78rem; opacity: .75; margin: .5rem 0 1.5rem; }
  .rj-legend i { display: inline-block; width: .7rem; height: .7rem; border-radius: 2px; margin: 0 .25rem 0 .7rem; vertical-align: -1px; }
  .rj-legend i:first-child { margin-left: 0; }
  .rj-cal-months, .rj-cal { display: grid; grid-template-columns: repeat(53, 1fr); gap: 2px; }
  .rj-cal-months { font-size: .65rem; opacity: .6; margin-top: 1rem; }
  .rj-cal { grid-template-rows: repeat(7, auto); grid-auto-flow: column; }
  .rj-cal i, .rj-legend .l0, .rj-legend .l1, .rj-legend .l2, .rj-legend .l3 { aspect-ratio: 1; border-radius: 2px; }
  .rj-cal i { cursor: default; }
  .rj .l0 { background: rgba(255,255,255,.06); }
  .rj .l1 { background: #5d7a68; } .rj .l2 { background: #93b3a0; } .rj .l3 { background: #cfe3d4; }
  .rj .pad { background: none; }
  .rj-legend .l0 { margin-left: .3rem; } .rj-legend .l1, .rj-legend .l2, .rj-legend .l3 { margin: 0 0 0 2px; }
  .rj-stars { margin: 1rem 0 .5rem; }
  .rj-star { display: flex; align-items: center; gap: .6rem; margin: .35rem 0; font-size: .85rem; }
  .rj-star .rj-label { padding: 0; color: var(--gold); opacity: 1; letter-spacing: 1px; width: 5.2rem; }
  .rj-star .bar { height: .7rem; border-radius: 999px; background: var(--gold); }
  .rj-star .rj-num { margin-left: 0; padding: 0; }
  .rj-sub { font-size: .8rem; text-transform: uppercase; letter-spacing: .08em; opacity: .65; margin: 1.25rem 0 .4rem; }
  .rj-five { list-style: none; padding: 0; margin: 0 0 1rem; }
  .rj-five li { display: grid; grid-template-columns: 10px 1fr auto; column-gap: .75rem; align-items: baseline; padding: .55rem 0; border-bottom: 1px solid var(--border-color); }
  .rj-five li i { width: 8px; height: 1.1rem; border-radius: 2px; align-self: center; grid-row: span 2; }
  .rj-five .t { color: var(--heading-color); font-weight: 600; }
  .rj-five .a { grid-column: 2; font-size: .82rem; opacity: .7; }
  .rj-five .m { grid-column: 3; grid-row: 1; font-size: .78rem; color: var(--gold); }
  /* motion: plays once when each section scrolls into view */
  @keyframes rj-rise { from { transform: scaleY(0); } to { transform: scaleY(1); } }
  @keyframes rj-pop { from { opacity: 0; transform: scale(.3); } to { opacity: 1; transform: scale(1); } }
  @keyframes rj-grow { from { transform: scaleX(0); } to { transform: scaleX(1); } }
  @keyframes rj-in { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
  .rj-anim .rj-books i { transform-origin: bottom; }
  .rj-anim .rj-star .bar { transform-origin: left; }
  .rj-anim .rj-wait .rj-books i, .rj-anim .rj-wait.rj-cal i, .rj-anim .rj-wait .bar,
  .rj-anim .rj-wait.rj-five li, .rj-anim .rj-wait.rj-cards .rj-card { visibility: hidden; }
  .rj-anim .rj-go .rj-books i { animation: rj-rise .9s cubic-bezier(.2,.9,.3,1.2) backwards; animation-delay: var(--d); }
  .rj-anim .rj-go.rj-cal i { animation: rj-pop .7s ease-out backwards; animation-delay: var(--d); }
  .rj-anim .rj-go .bar { animation: rj-grow 1.6s cubic-bezier(.2,.8,.2,1) backwards; animation-delay: var(--d); }
  .rj-anim .rj-go.rj-five li, .rj-anim .rj-go.rj-cards .rj-card { animation: rj-in .9s ease-out backwards; animation-delay: var(--d); }
</style>

<div class="rj" markdown="1">

Here is everything I finished in 2026, counted up from my Goodreads shelf. My favourites have their own post, [Best Books of 2026]({{ '/best-books-of-2026/' | relative_url }}). This one is just the numbers. :)

<div class="rj-cards">
  <div class="rj-card"><b>103</b><span>finished this year</span></div>
  <div class="rj-card"><b>57</b><span>books (48 fiction, 9 nonfiction)</span></div>
  <div class="rj-card"><b>46</b><span>manga volumes</span></div>
  <div class="rj-card"><b>4.2★</b><span>average of the 57 I rated</span></div>
  <div class="rj-card"><b>7</b><span>re-reads</span></div>
  <div class="rj-card"><b>89</b><span>days I finished something</span></div>
  <div class="rj-card"><b>7</b><span>days in a row, my longest streak</span></div>
</div>

---

#### **My 2026 bookshelf**

One spine for every read, in the order I finished them. Hover over a spine to see the book.

<div class="rj-shelf">
  <div class="rj-month"><span class="rj-label">Jan</span><span class="rj-books"><i class="fic" style="height:36px" title="Strange Houses · Uketsu"></i><i class="non" style="height:33px" title="When Breath Becomes Air · Paul Kalanithi · ★★★★"></i><i class="non" style="height:46px" title="The Soul of a New Machine · Tracy Kidder · ★★★★★"></i><i class="fic" style="height:43px" title="Ghost Town · Kevin Chen · ★★★★"></i></span><span class="rj-num">4</span></div>
  <div class="rj-month"><span class="rj-label">Feb</span><span class="rj-books"><i class="non" style="height:39px" title="Skunk Works · Ben R. Rich · ★★★★"></i><i class="fic" style="height:39px" title="Invisible Helix · Keigo Higashino · ★★★★"></i><i class="fic" style="height:31px" title="Silent Parade · Keigo Higashino"></i></span><span class="rj-num">3</span></div>
  <div class="rj-month"><span class="rj-label">Mar</span><span class="rj-books"><i class="non" style="height:43px" title="Breakneck · Dan Wang · ★★★★★"></i><i class="fic" style="height:32px" title="Tomorrow, and Tomorrow, and Tomorrow · Gabrielle Zevin · ★★★★"></i><i class="fic" style="height:39px" title="Home Before Dark · Riley Sager · ★★★"></i></span><span class="rj-num">3</span></div>
  <div class="rj-month"><span class="rj-label">Apr</span><span class="rj-books"><i class="fic" style="height:34px" title="Kitchen · Banana Yoshimoto · ★★★★"></i><i class="fic" style="height:40px" title="A Game of Thrones · George R.R. Martin · ★★★★★"></i><i class="non" style="height:35px" title="Fundamentals of Data Engineering · Joe Reis"></i><i class="fic" style="height:31px" title="Eight Perfect Murders · Peter Swanson · ★★★★"></i><i class="fic" style="height:44px" title="The Song of Achilles · Madeline Miller"></i><i class="fic" style="height:41px" title="The Alchemist · Paulo Coelho"></i><i class="fic" style="height:45px" title="Project Hail Mary · Andy Weir · ★★★★"></i></span><span class="rj-num">7</span></div>
  <div class="rj-month"><span class="rj-label">May</span><span class="rj-books"><i class="fic" style="height:37px" title="Guilt · Keigo Higashino · ★★★★"></i><i class="manga" style="height:38px" title="Case Closed, Vol. 1 · Gosho Aoyama"></i><i class="fic" style="height:30px" title="The Woman in Cabin 10 · Ruth Ware"></i><i class="fic" style="height:35px" title="Grotesque · Natsuo Kirino · ★★★★"></i><i class="fic" style="height:40px" title="Real World · Natsuo Kirino · ★★★★"></i></span><span class="rj-num">5</span></div>
  <div class="rj-month"><span class="rj-label">Jun</span><span class="rj-books"><i class="non" style="height:35px" title="Empire of AI · Karen Hao"></i><i class="fic" style="height:44px" title="My Husband&#x27;s Wife · Alice Feeney · ★★★★"></i><i class="fic" style="height:46px" title="Never Lie · Freida McFadden"></i><i class="fic" style="height:33px" title="Japanese Gothic · Kylie Lee Baker"></i><i class="non" style="height:39px" title="Designing Machine Learning Systems · Chip Huyen · ★★★★★"></i><i class="manga" style="height:32px" title="Case Closed, Vol. 2 · Gosho Aoyama"></i><i class="manga" style="height:39px" title="Case Closed, Vol. 3 · Gosho Aoyama"></i><i class="fic" style="height:36px" title="Anatomy of an Alibi · Ashley Elston · ★★★"></i><i class="manga" style="height:34px" title="Naruto, Vol. 1 · Masashi Kishimoto · ★★★★★"></i><i class="fic" style="height:32px" title="Les Misérables · Victor Hugo"></i><i class="manga" style="height:30px" title="Sakamoto Days, Vol. 2 · Yuto Suzuki · ★★★★★"></i><i class="fic" style="height:34px" title="Mad Honey · Jodi Picoult · ★★"></i></span><span class="rj-num">12</span></div>
  <div class="rj-month"><span class="rj-label">Jul</span><span class="rj-books"><i class="manga" style="height:45px" title="Death Note, Vol. 1 · Tsugumi Ohba · ★★★★★"></i><i class="fic" style="height:46px" title="Lost Lambs · Madeline Cash · ★★★"></i><i class="manga" style="height:41px" title="Death Note, Vol. 2 · Tsugumi Ohba · ★★★★★"></i><i class="manga" style="height:38px" title="Sakamoto Days, Vol. 4 · Yuto Suzuki"></i><i class="manga" style="height:41px" title="Sakamoto Days, Vol. 3 · Yuto Suzuki"></i><i class="manga" style="height:34px" title="Sakamoto Days, Vol. 5 · Yuto Suzuki"></i><i class="fic" style="height:35px" title="Dear Debbie · Freida McFadden"></i><i class="fic" style="height:37px" title="Kafka on the Shore · Haruki Murakami · ★★★★"></i><i class="manga" style="height:31px" title="Sakamoto Days, Vol. 7 · Yuto Suzuki"></i><i class="manga" style="height:30px" title="Sakamoto Days, Vol. 6 · Yuto Suzuki"></i><i class="manga" style="height:44px" title="Sakamoto Days, Vol. 8 · Yuto Suzuki · ★★★★"></i><i class="manga" style="height:36px" title="Death Note, Vol. 3 · Tsugumi Ohba · ★★★★★"></i><i class="manga" style="height:33px" title="Death Note, Vol. 4 · Tsugumi Ohba · ★★★★★"></i></span><span class="rj-num">13</span></div>
  <div class="rj-month"><span class="rj-label">Aug</span><span class="rj-books"><i class="fic" style="height:37px" title="Malice · Keigo Higashino · ★★★★★"></i><i class="fic" style="height:32px" title="Battle Royale · Koushun Takami · ★★★★★"></i><i class="manga" style="height:44px" title="Death Note, Vol. 5 · Tsugumi Ohba · ★★★"></i><i class="fic" style="height:36px" title="The Miracles of the Namiya General Store · Keigo Higashino · ★★★★★"></i><i class="manga" style="height:43px" title="Death Note, Vol. 6 · Tsugumi Ohba · ★★★★★"></i><i class="fic" style="height:40px" title="1984 · George Orwell · ★★★★★"></i><i class="fic" style="height:35px" title="Animal Farm · George Orwell · ★★★★★"></i><i class="fic" style="height:44px" title="A Death in Tokyo · Keigo Higashino · ★★★★★"></i><i class="manga" style="height:32px" title="Monster: Perfect Edition, Vol. 1 · Naoki Urasawa · ★★★★★"></i></span><span class="rj-num">9</span></div>
  <div class="rj-month"><span class="rj-label">Sep</span><span class="rj-books"><i class="fic" style="height:35px" title="Severance · Ling Ma · ★★★"></i><i class="manga" style="height:35px" title="Case Closed, Vol. 4 · Gosho Aoyama"></i><i class="manga" style="height:35px" title="Case Closed, Vol. 5 · Gosho Aoyama"></i><i class="fic" style="height:42px" title="In the Miso Soup · Ryū Murakami · ★★★★"></i><i class="manga" style="height:33px" title="Case Closed, Vol. 6 · Gosho Aoyama"></i><i class="manga" style="height:35px" title="Case Closed, Vol. 7 · Gosho Aoyama"></i><i class="manga" style="height:41px" title="Case Closed, Vol. 8 · Gosho Aoyama"></i><i class="manga" style="height:30px" title="Case Closed, Vol. 9 · Gosho Aoyama"></i><i class="fic" style="height:42px" title="Strange Pictures · Uketsu · ★★★★★"></i><i class="manga" style="height:37px" title="Case Closed, Vol. 10 · Gosho Aoyama"></i><i class="manga" style="height:34px" title="Case Closed, Vol. 11 · Gosho Aoyama"></i><i class="manga" style="height:36px" title="Case Closed, Vol. 12 · Gosho Aoyama"></i><i class="manga" style="height:41px" title="Case Closed, Vol. 13 · Gosho Aoyama"></i><i class="manga" style="height:31px" title="Case Closed, Vol. 15 · Gosho Aoyama"></i><i class="manga" style="height:42px" title="Case Closed, Vol. 14 · Gosho Aoyama"></i><i class="manga" style="height:38px" title="Case Closed, Vol. 16 · Gosho Aoyama"></i><i class="manga" style="height:45px" title="Case Closed, Vol. 18 · Gosho Aoyama"></i><i class="manga" style="height:45px" title="Case Closed, Vol. 17 · Gosho Aoyama"></i></span><span class="rj-num">18</span></div>
  <div class="rj-month"><span class="rj-label">Oct</span><span class="rj-books"><i class="fic" style="height:37px" title="The Final Curtain · Keigo Higashino · ★★★★★"></i><i class="manga" style="height:37px" title="Case Closed, Vol. 19 · Gosho Aoyama"></i><i class="manga" style="height:42px" title="Case Closed, Vol. 20 · Gosho Aoyama"></i><i class="manga" style="height:42px" title="Case Closed, Vol. 21 · Gosho Aoyama"></i><i class="fic" style="height:33px" title="Confessions · Kanae Minato · ★★★★"></i><i class="manga" style="height:31px" title="Case Closed, Vol. 22 · Gosho Aoyama"></i><i class="non" style="height:45px" title="ADHD 2.0 · Edward M. Hallowell · ★★★★"></i><i class="manga" style="height:31px" title="Case Closed, Vol. 23 · Gosho Aoyama"></i><i class="manga" style="height:33px" title="Case Closed, Vol. 24 · Gosho Aoyama"></i><i class="manga" style="height:38px" title="Case Closed, Vol. 25 · Gosho Aoyama"></i><i class="manga" style="height:43px" title="Case Closed, Vol. 26 · Gosho Aoyama"></i><i class="manga" style="height:44px" title="Case Closed, Vol. 27 · Gosho Aoyama"></i><i class="fic" style="height:32px" title="Con Chó Nhỏ Mang Giỏ Hoa Hồng · Nguyễn Nhật Ánh · ★★★"></i><i class="fic" style="height:44px" title="Sunrise on the Reaping · Suzanne Collins · ★★★★"></i></span><span class="rj-num">14</span></div>
  <div class="rj-month"><span class="rj-label">Nov</span><span class="rj-books"><i class="manga" style="height:38px" title="Case Closed, Vol. 28 · Gosho Aoyama"></i><i class="fic" style="height:36px" title="The Calamity Club · Kathryn Stockett · ★★★★★"></i><i class="manga" style="height:35px" title="Case Closed, Vol. 29 · Gosho Aoyama"></i><i class="fic" style="height:44px" title="The Caretaker · Marcus Kliewer · ★★★"></i><i class="fic" style="height:34px" title="The Witch · Freida McFadden · ★★★"></i><i class="manga" style="height:30px" title="Case Closed, Vol. 30 · Gosho Aoyama"></i><i class="fic" style="height:36px" title="Molka · Monika Kim · ★★★★"></i><i class="fic" style="height:34px" title="The Eyes Are the Best Part · Monika Kim · ★★★★"></i><i class="fic" style="height:33px" title="Remarkably Bright Creatures · Shelby Van Pelt · ★★★"></i><i class="fic" style="height:35px" title="Laplace&#x27;s Witch · Keigo Higashino · ★★★★"></i><i class="manga" style="height:40px" title="Monster: Perfect Edition, Vol. 2 · Naoki Urasawa · ★★★★★"></i><i class="fic" style="height:38px" title="Out · Natsuo Kirino · ★★★★"></i></span><span class="rj-num">12</span></div>
  <div class="rj-month"><span class="rj-label">Dec</span><span class="rj-books"><i class="fic" style="height:40px" title="A Good Girl&#x27;s Guide to Murder · Holly Jackson · ★★★★"></i><i class="fic" style="height:35px" title="The Help · Kathryn Stockett · ★★★★★"></i><i class="non" style="height:38px" title="Careless People · Sarah Wynn-Williams · ★★★"></i></span><span class="rj-num">3</span></div>
</div>
<div class="rj-legend"><i class="fic"></i>fiction <i class="non"></i>nonfiction <i class="manga"></i>manga</div>

- **Busiest month:** September, with 18. Fifteen of those were *Case Closed*.
- **Quietest months:** February, March and December, with 3 each.
- **Second half vs. first half:** 69 from July to December, about twice the 34 from January to June.
- **Books only:** without manga, every month had between 3 and 8 books. June and November had the most (8 each).

---

#### **A year of finishing**

Every square is a day, and the brighter it is, the more I finished. Hover over a square to see what it was.

<div class="rj-cal-months"><span style="grid-column:1">Jan</span><span style="grid-column:6">Feb</span><span style="grid-column:10">Mar</span><span style="grid-column:14">Apr</span><span style="grid-column:18">May</span><span style="grid-column:23">Jun</span><span style="grid-column:27">Jul</span><span style="grid-column:31">Aug</span><span style="grid-column:36">Sep</span><span style="grid-column:40">Oct</span><span style="grid-column:45">Nov</span><span style="grid-column:49">Dec</span></div>
<div class="rj-cal"><i class="pad"></i><i class="pad"></i><i class="pad"></i><i class="pad"></i><i class="l0" title="Jan 1"></i><i class="l0" title="Jan 2"></i><i class="l0" title="Jan 3"></i><i class="l1" title="Jan 4: When Breath Becomes Air"></i><i class="l0" title="Jan 5"></i><i class="l0" title="Jan 6"></i><i class="l0" title="Jan 7"></i><i class="l0" title="Jan 8"></i><i class="l0" title="Jan 9"></i><i class="l0" title="Jan 10"></i><i class="l0" title="Jan 11"></i><i class="l0" title="Jan 12"></i><i class="l0" title="Jan 13"></i><i class="l0" title="Jan 14"></i><i class="l0" title="Jan 15"></i><i class="l0" title="Jan 16"></i><i class="l0" title="Jan 17"></i><i class="l1" title="Jan 18: The Soul of a New Machine"></i><i class="l0" title="Jan 19"></i><i class="l0" title="Jan 20"></i><i class="l0" title="Jan 21"></i><i class="l0" title="Jan 22"></i><i class="l0" title="Jan 23"></i><i class="l0" title="Jan 24"></i><i class="l0" title="Jan 25"></i><i class="l0" title="Jan 26"></i><i class="l0" title="Jan 27"></i><i class="l0" title="Jan 28"></i><i class="l0" title="Jan 29"></i><i class="l1" title="Jan 30: Ghost Town"></i><i class="l0" title="Jan 31"></i><i class="l0" title="Feb 1"></i><i class="l0" title="Feb 2"></i><i class="l0" title="Feb 3"></i><i class="l0" title="Feb 4"></i><i class="l0" title="Feb 5"></i><i class="l0" title="Feb 6"></i><i class="l0" title="Feb 7"></i><i class="l1" title="Feb 8: Skunk Works"></i><i class="l1" title="Feb 9: Invisible Helix"></i><i class="l0" title="Feb 10"></i><i class="l0" title="Feb 11"></i><i class="l0" title="Feb 12"></i><i class="l0" title="Feb 13"></i><i class="l0" title="Feb 14"></i><i class="l0" title="Feb 15"></i><i class="l0" title="Feb 16"></i><i class="l0" title="Feb 17"></i><i class="l0" title="Feb 18"></i><i class="l0" title="Feb 19"></i><i class="l0" title="Feb 20"></i><i class="l0" title="Feb 21"></i><i class="l0" title="Feb 22"></i><i class="l0" title="Feb 23"></i><i class="l1" title="Feb 24: Silent Parade"></i><i class="l0" title="Feb 25"></i><i class="l0" title="Feb 26"></i><i class="l0" title="Feb 27"></i><i class="l0" title="Feb 28"></i><i class="l0" title="Mar 1"></i><i class="l0" title="Mar 2"></i><i class="l1" title="Mar 3: Breakneck"></i><i class="l0" title="Mar 4"></i><i class="l0" title="Mar 5"></i><i class="l0" title="Mar 6"></i><i class="l0" title="Mar 7"></i><i class="l0" title="Mar 8"></i><i class="l0" title="Mar 9"></i><i class="l0" title="Mar 10"></i><i class="l0" title="Mar 11"></i><i class="l0" title="Mar 12"></i><i class="l0" title="Mar 13"></i><i class="l0" title="Mar 14"></i><i class="l0" title="Mar 15"></i><i class="l0" title="Mar 16"></i><i class="l0" title="Mar 17"></i><i class="l0" title="Mar 18"></i><i class="l0" title="Mar 19"></i><i class="l0" title="Mar 20"></i><i class="l0" title="Mar 21"></i><i class="l0" title="Mar 22"></i><i class="l1" title="Mar 23: Tomorrow, and Tomorrow, and Tomorrow"></i><i class="l0" title="Mar 24"></i><i class="l0" title="Mar 25"></i><i class="l0" title="Mar 26"></i><i class="l0" title="Mar 27"></i><i class="l0" title="Mar 28"></i><i class="l0" title="Mar 29"></i><i class="l0" title="Mar 30"></i><i class="l1" title="Mar 31: Home Before Dark"></i><i class="l0" title="Apr 1"></i><i class="l0" title="Apr 2"></i><i class="l0" title="Apr 3"></i><i class="l0" title="Apr 4"></i><i class="l0" title="Apr 5"></i><i class="l0" title="Apr 6"></i><i class="l1" title="Apr 7: Kitchen"></i><i class="l0" title="Apr 8"></i><i class="l0" title="Apr 9"></i><i class="l0" title="Apr 10"></i><i class="l0" title="Apr 11"></i><i class="l1" title="Apr 12: A Game of Thrones"></i><i class="l0" title="Apr 13"></i><i class="l0" title="Apr 14"></i><i class="l2" title="Apr 15: Eight Perfect Murders, Fundamentals of Data Engineering"></i><i class="l0" title="Apr 16"></i><i class="l0" title="Apr 17"></i><i class="l1" title="Apr 18: The Song of Achilles"></i><i class="l1" title="Apr 19: The Alchemist"></i><i class="l0" title="Apr 20"></i><i class="l0" title="Apr 21"></i><i class="l0" title="Apr 22"></i><i class="l0" title="Apr 23"></i><i class="l0" title="Apr 24"></i><i class="l0" title="Apr 25"></i><i class="l0" title="Apr 26"></i><i class="l0" title="Apr 27"></i><i class="l0" title="Apr 28"></i><i class="l0" title="Apr 29"></i><i class="l1" title="Apr 30: Project Hail Mary"></i><i class="l0" title="May 1"></i><i class="l0" title="May 2"></i><i class="l0" title="May 3"></i><i class="l0" title="May 4"></i><i class="l0" title="May 5"></i><i class="l0" title="May 6"></i><i class="l0" title="May 7"></i><i class="l0" title="May 8"></i><i class="l0" title="May 9"></i><i class="l0" title="May 10"></i><i class="l0" title="May 11"></i><i class="l0" title="May 12"></i><i class="l0" title="May 13"></i><i class="l1" title="May 14: Guilt"></i><i class="l0" title="May 15"></i><i class="l0" title="May 16"></i><i class="l0" title="May 17"></i><i class="l0" title="May 18"></i><i class="l0" title="May 19"></i><i class="l0" title="May 20"></i><i class="l0" title="May 21"></i><i class="l2" title="May 22: The Woman in Cabin 10, Case Closed, Vol. 1"></i><i class="l0" title="May 23"></i><i class="l0" title="May 24"></i><i class="l0" title="May 25"></i><i class="l0" title="May 26"></i><i class="l1" title="May 27: Grotesque"></i><i class="l0" title="May 28"></i><i class="l1" title="May 29: Real World"></i><i class="l0" title="May 30"></i><i class="l0" title="May 31"></i><i class="l0" title="Jun 1"></i><i class="l0" title="Jun 2"></i><i class="l1" title="Jun 3: Empire of AI"></i><i class="l0" title="Jun 4"></i><i class="l1" title="Jun 5: My Husband&#x27;s Wife"></i><i class="l0" title="Jun 6"></i><i class="l1" title="Jun 7: Never Lie"></i><i class="l1" title="Jun 8: Japanese Gothic"></i><i class="l0" title="Jun 9"></i><i class="l0" title="Jun 10"></i><i class="l0" title="Jun 11"></i><i class="l1" title="Jun 12: Designing Machine Learning Systems"></i><i class="l0" title="Jun 13"></i><i class="l0" title="Jun 14"></i><i class="l0" title="Jun 15"></i><i class="l0" title="Jun 16"></i><i class="l1" title="Jun 17: Case Closed, Vol. 2"></i><i class="l2" title="Jun 18: Anatomy of an Alibi, Case Closed, Vol. 3"></i><i class="l0" title="Jun 19"></i><i class="l0" title="Jun 20"></i><i class="l0" title="Jun 21"></i><i class="l1" title="Jun 22: Naruto, Vol. 1"></i><i class="l0" title="Jun 23"></i><i class="l0" title="Jun 24"></i><i class="l0" title="Jun 25"></i><i class="l1" title="Jun 26: Les Misérables"></i><i class="l0" title="Jun 27"></i><i class="l1" title="Jun 28: Sakamoto Days, Vol. 2"></i><i class="l0" title="Jun 29"></i><i class="l1" title="Jun 30: Mad Honey"></i><i class="l0" title="Jul 1"></i><i class="l0" title="Jul 2"></i><i class="l0" title="Jul 3"></i><i class="l0" title="Jul 4"></i><i class="l0" title="Jul 5"></i><i class="l1" title="Jul 6: Death Note, Vol. 1"></i><i class="l1" title="Jul 7: Lost Lambs"></i><i class="l0" title="Jul 8"></i><i class="l0" title="Jul 9"></i><i class="l0" title="Jul 10"></i><i class="l0" title="Jul 11"></i><i class="l0" title="Jul 12"></i><i class="l1" title="Jul 13: Death Note, Vol. 2"></i><i class="l0" title="Jul 14"></i><i class="l2" title="Jul 15: Sakamoto Days, Vol. 3, Sakamoto Days, Vol. 4"></i><i class="l0" title="Jul 16"></i><i class="l0" title="Jul 17"></i><i class="l0" title="Jul 18"></i><i class="l3" title="Jul 19: Kafka on the Shore, Dear Debbie, Sakamoto Days, Vol. 5"></i><i class="l2" title="Jul 20: Sakamoto Days, Vol. 6, Sakamoto Days, Vol. 7"></i><i class="l1" title="Jul 21: Sakamoto Days, Vol. 8"></i><i class="l0" title="Jul 22"></i><i class="l0" title="Jul 23"></i><i class="l0" title="Jul 24"></i><i class="l0" title="Jul 25"></i><i class="l1" title="Jul 26: Death Note, Vol. 3"></i><i class="l0" title="Jul 27"></i><i class="l0" title="Jul 28"></i><i class="l1" title="Jul 29: Death Note, Vol. 4"></i><i class="l0" title="Jul 30"></i><i class="l0" title="Jul 31"></i><i class="l0" title="Aug 1"></i><i class="l1" title="Aug 2: Malice"></i><i class="l0" title="Aug 3"></i><i class="l0" title="Aug 4"></i><i class="l0" title="Aug 5"></i><i class="l0" title="Aug 6"></i><i class="l0" title="Aug 7"></i><i class="l0" title="Aug 8"></i><i class="l0" title="Aug 9"></i><i class="l1" title="Aug 10: Battle Royale"></i><i class="l0" title="Aug 11"></i><i class="l0" title="Aug 12"></i><i class="l1" title="Aug 13: Death Note, Vol. 5"></i><i class="l0" title="Aug 14"></i><i class="l0" title="Aug 15"></i><i class="l0" title="Aug 16"></i><i class="l0" title="Aug 17"></i><i class="l0" title="Aug 18"></i><i class="l1" title="Aug 19: The Miracles of the Namiya General Store"></i><i class="l0" title="Aug 20"></i><i class="l1" title="Aug 21: Death Note, Vol. 6"></i><i class="l0" title="Aug 22"></i><i class="l1" title="Aug 23: 1984"></i><i class="l0" title="Aug 24"></i><i class="l1" title="Aug 25: Animal Farm"></i><i class="l0" title="Aug 26"></i><i class="l1" title="Aug 27: A Death in Tokyo"></i><i class="l0" title="Aug 28"></i><i class="l0" title="Aug 29"></i><i class="l1" title="Aug 30: Monster: Perfect Edition, Vol. 1"></i><i class="l0" title="Aug 31"></i><i class="l0" title="Sep 1"></i><i class="l0" title="Sep 2"></i><i class="l0" title="Sep 3"></i><i class="l0" title="Sep 4"></i><i class="l0" title="Sep 5"></i><i class="l0" title="Sep 6"></i><i class="l0" title="Sep 7"></i><i class="l1" title="Sep 8: Severance"></i><i class="l0" title="Sep 9"></i><i class="l0" title="Sep 10"></i><i class="l0" title="Sep 11"></i><i class="l0" title="Sep 12"></i><i class="l0" title="Sep 13"></i><i class="l1" title="Sep 14: Case Closed, Vol. 4"></i><i class="l1" title="Sep 15: Case Closed, Vol. 5"></i><i class="l1" title="Sep 16: In the Miso Soup"></i><i class="l1" title="Sep 17: Case Closed, Vol. 6"></i><i class="l0" title="Sep 18"></i><i class="l0" title="Sep 19"></i><i class="l1" title="Sep 20: Case Closed, Vol. 7"></i><i class="l1" title="Sep 21: Case Closed, Vol. 8"></i><i class="l2" title="Sep 22: Strange Pictures, Case Closed, Vol. 9"></i><i class="l0" title="Sep 23"></i><i class="l1" title="Sep 24: Case Closed, Vol. 10"></i><i class="l1" title="Sep 25: Case Closed, Vol. 11"></i><i class="l1" title="Sep 26: Case Closed, Vol. 12"></i><i class="l1" title="Sep 27: Case Closed, Vol. 13"></i><i class="l2" title="Sep 28: Case Closed, Vol. 14, Case Closed, Vol. 15"></i><i class="l1" title="Sep 29: Case Closed, Vol. 16"></i><i class="l2" title="Sep 30: Case Closed, Vol. 17, Case Closed, Vol. 18"></i><i class="l0" title="Oct 1"></i><i class="l1" title="Oct 2: Case Closed, Vol. 19"></i><i class="l1" title="Oct 3: Case Closed, Vol. 20"></i><i class="l1" title="Oct 4: Case Closed, Vol. 21"></i><i class="l1" title="Oct 5: Confessions"></i><i class="l0" title="Oct 6"></i><i class="l0" title="Oct 7"></i><i class="l1" title="Oct 8: Case Closed, Vol. 22"></i><i class="l0" title="Oct 9"></i><i class="l0" title="Oct 10"></i><i class="l1" title="Oct 11: ADHD 2.0"></i><i class="l0" title="Oct 12"></i><i class="l0" title="Oct 13"></i><i class="l0" title="Oct 14"></i><i class="l0" title="Oct 15"></i><i class="l0" title="Oct 16"></i><i class="l0" title="Oct 17"></i><i class="l1" title="Oct 18: Case Closed, Vol. 23"></i><i class="l0" title="Oct 19"></i><i class="l0" title="Oct 20"></i><i class="l1" title="Oct 21: Case Closed, Vol. 24"></i><i class="l0" title="Oct 22"></i><i class="l0" title="Oct 23"></i><i class="l0" title="Oct 24"></i><i class="l1" title="Oct 25: Case Closed, Vol. 25"></i><i class="l0" title="Oct 26"></i><i class="l1" title="Oct 27: Case Closed, Vol. 26"></i><i class="l2" title="Oct 28: Con Chó Nhỏ Mang Giỏ Hoa Hồng, Case Closed, Vol. 27"></i><i class="l1" title="Oct 29: Sunrise on the Reaping"></i><i class="l0" title="Oct 30"></i><i class="l0" title="Oct 31"></i><i class="l0" title="Nov 1"></i><i class="l0" title="Nov 2"></i><i class="l0" title="Nov 3"></i><i class="l0" title="Nov 4"></i><i class="l0" title="Nov 5"></i><i class="l1" title="Nov 6: The Calamity Club"></i><i class="l0" title="Nov 7"></i><i class="l1" title="Nov 8: Case Closed, Vol. 29"></i><i class="l0" title="Nov 9"></i><i class="l1" title="Nov 10: The Caretaker"></i><i class="l0" title="Nov 11"></i><i class="l1" title="Nov 12: The Witch"></i><i class="l1" title="Nov 13: Case Closed, Vol. 30"></i><i class="l0" title="Nov 14"></i><i class="l1" title="Nov 15: Molka"></i><i class="l0" title="Nov 16"></i><i class="l1" title="Nov 17: The Eyes Are the Best Part"></i><i class="l0" title="Nov 18"></i><i class="l0" title="Nov 19"></i><i class="l1" title="Nov 20: Remarkably Bright Creatures"></i><i class="l0" title="Nov 21"></i><i class="l0" title="Nov 22"></i><i class="l1" title="Nov 23: Laplace&#x27;s Witch"></i><i class="l0" title="Nov 24"></i><i class="l0" title="Nov 25"></i><i class="l0" title="Nov 26"></i><i class="l1" title="Nov 27: Monster: Perfect Edition, Vol. 2"></i><i class="l0" title="Nov 28"></i><i class="l0" title="Nov 29"></i><i class="l1" title="Nov 30: Out"></i><i class="l0" title="Dec 1"></i><i class="l0" title="Dec 2"></i><i class="l0" title="Dec 3"></i><i class="l0" title="Dec 4"></i><i class="l0" title="Dec 5"></i><i class="l0" title="Dec 6"></i><i class="l0" title="Dec 7"></i><i class="l0" title="Dec 8"></i><i class="l0" title="Dec 9"></i><i class="l1" title="Dec 10: A Good Girl&#x27;s Guide to Murder"></i><i class="l0" title="Dec 11"></i><i class="l0" title="Dec 12"></i><i class="l0" title="Dec 13"></i><i class="l0" title="Dec 14"></i><i class="l0" title="Dec 15"></i><i class="l0" title="Dec 16"></i><i class="l0" title="Dec 17"></i><i class="l1" title="Dec 18: The Help"></i><i class="l0" title="Dec 19"></i><i class="l0" title="Dec 20"></i><i class="l0" title="Dec 21"></i><i class="l0" title="Dec 22"></i><i class="l0" title="Dec 23"></i><i class="l0" title="Dec 24"></i><i class="l0" title="Dec 25"></i><i class="l0" title="Dec 26"></i><i class="l0" title="Dec 27"></i><i class="l0" title="Dec 28"></i><i class="l1" title="Dec 29: Careless People"></i><i class="l0" title="Dec 30"></i><i class="l0" title="Dec 31"></i></div>
<div class="rj-legend">fewer <i class="l0"></i><i class="l1"></i><i class="l2"></i><i class="l3"></i> more</div>

- **Biggest day:** July 19, with three (*Kafka on the Shore*, *Dear Debbie* and *Sakamoto Days*, Vol. 5).
- **Longest streak:** seven days in a row, September 24 to 30, all *Case Closed*.
- Three reads have only a month on Goodreads, not a day, so they are not on the calendar.

---

#### **How I rated them**

<div class="rj-stars">
  <div class="rj-star"><span class="rj-label">★★★★★</span><span class="bar" style="width:70.0%"></span><span class="rj-num">23</span></div>
  <div class="rj-star"><span class="rj-label">★★★★</span><span class="bar" style="width:70.0%"></span><span class="rj-num">23</span></div>
  <div class="rj-star"><span class="rj-label">★★★</span><span class="bar" style="width:30.4%"></span><span class="rj-num">10</span></div>
  <div class="rj-star"><span class="rj-label">★★</span><span class="bar" style="width:3.0%"></span><span class="rj-num">1</span></div>
  <div class="rj-star"><span class="rj-label">★</span><span class="bar" style="width:0.0%"></span><span class="rj-num">0</span></div>
</div>

I rated 57 of the 103 and left the rest blank, including every volume of *Case Closed*. There were no 1-star reads, and only one 2-star (*Mad Honey*).

---

#### **All my 5-star reads**

All 23 of them, in the order I read them.

<p class="rj-sub">Books · 14</p>
<ul class="rj-five">
  <li><i class="non"></i><span class="t">The Soul of a New Machine</span><span class="a">Tracy Kidder</span><span class="m">Jan</span></li>
  <li><i class="non"></i><span class="t">Breakneck</span><span class="a">Dan Wang</span><span class="m">Mar</span></li>
  <li><i class="fic"></i><span class="t">A Game of Thrones</span><span class="a">George R.R. Martin</span><span class="m">Apr</span></li>
  <li><i class="non"></i><span class="t">Designing Machine Learning Systems</span><span class="a">Chip Huyen</span><span class="m">Jun</span></li>
  <li><i class="fic"></i><span class="t">Malice</span><span class="a">Keigo Higashino</span><span class="m">Aug</span></li>
  <li><i class="fic"></i><span class="t">Battle Royale</span><span class="a">Koushun Takami</span><span class="m">Aug</span></li>
  <li><i class="fic"></i><span class="t">The Miracles of the Namiya General Store</span><span class="a">Keigo Higashino</span><span class="m">Aug</span></li>
  <li><i class="fic"></i><span class="t">1984</span><span class="a">George Orwell</span><span class="m">Aug</span></li>
  <li><i class="fic"></i><span class="t">Animal Farm</span><span class="a">George Orwell</span><span class="m">Aug</span></li>
  <li><i class="fic"></i><span class="t">A Death in Tokyo</span><span class="a">Keigo Higashino</span><span class="m">Aug</span></li>
  <li><i class="fic"></i><span class="t">Strange Pictures</span><span class="a">Uketsu</span><span class="m">Sep</span></li>
  <li><i class="fic"></i><span class="t">The Final Curtain</span><span class="a">Keigo Higashino</span><span class="m">Oct</span></li>
  <li><i class="fic"></i><span class="t">The Calamity Club</span><span class="a">Kathryn Stockett</span><span class="m">Nov</span></li>
  <li><i class="fic"></i><span class="t">The Help</span><span class="a">Kathryn Stockett</span><span class="m">Dec</span></li>
</ul>
<p class="rj-sub">Manga · 9 volumes</p>
<ul class="rj-five">
  <li><i class="manga"></i><span class="t">Naruto, Vol. 1</span><span class="a">Masashi Kishimoto</span><span class="m">Jun</span></li>
  <li><i class="manga"></i><span class="t">Sakamoto Days, Vol. 2</span><span class="a">Yuto Suzuki</span><span class="m">Jun</span></li>
  <li><i class="manga"></i><span class="t">Death Note, Vols. 1, 2, 3, 4 and 6</span><span class="a">Tsugumi Ohba</span><span class="m">Jul–Aug</span></li>
  <li><i class="manga"></i><span class="t">Monster: Perfect Edition, Vols. 1–2</span><span class="a">Naoki Urasawa</span><span class="m">Aug & Nov</span></li>
</ul>

---

#### **Who I read the most**

| Author | Reads |
|---|---|
| Gosho Aoyama (*Case Closed*) | 30 |
| Keigo Higashino | 8 |
| Yuto Suzuki (*Sakamoto Days*) | 7 |
| Tsugumi Ohba (*Death Note*) | 6 |
| Natsuo Kirino | 3 |
| Freida McFadden | 3 |

---

#### **Series I worked through**

- *Case Closed*, Vols. 1–30, from May to November
- *Sakamoto Days*, Vols. 2–8
- *Death Note*, Vols. 1–6, all in July and August
- *Monster: Perfect Edition*, Vols. 1–2
- *Naruto*, Vol. 1

---

#### **Re-reads**

Seven were re-reads: *Con Chó Nhỏ Mang Giỏ Hoa Hồng* (last read in 2017), *Malice* and *The Miracles of the Namiya General Store* (2022), *Grotesque*, *Confessions* and *A Death in Tokyo* (2024), and *Guilt* (2025).

---

That's my year in numbers. :)

</div>

<script>
(function () {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches || !('IntersectionObserver' in window)) return;
  var root = document.querySelector('.rj'); if (!root) return;
  root.classList.add('rj-anim');
  var groups = [
    ['.rj-cards', '.rj-card', 160],
    ['.rj-shelf', '.rj-books i', 40],
    ['.rj-cal', 'i', 0],
    ['.rj-stars', '.bar', 280],
    ['.rj-five', 'li', 110]
  ];
  groups.forEach(function (g) {
    root.querySelectorAll(g[0]).forEach(function (box) {
      box.classList.add('rj-wait');
      box.querySelectorAll(g[1]).forEach(function (el, i) {
        var d = g[0] === '.rj-cal' ? Math.floor(i / 7) * 60 + (i % 7) * 15 : i * g[2];
        el.style.setProperty('--d', d + 'ms');
      });
    });
  });
  function countUp(card) {
    var b = card.querySelector('b'), txt = b.textContent, m = txt.match(/[\d.]+/);
    if (!m) return;
    var end = parseFloat(m[0]), dec = (m[0].split('.')[1] || '').length, t0 = null;
    function step(t) {
      if (!t0) t0 = t;
      var k = Math.min((t - t0) / 2000, 1), e = 1 - Math.pow(1 - k, 3);
      b.textContent = txt.replace(m[0], (end * e).toFixed(dec));
      if (k < 1) requestAnimationFrame(step);
    }
    requestAnimationFrame(step);
  }
  var io = new IntersectionObserver(function (entries) {
    entries.forEach(function (en) {
      if (!en.isIntersecting) return;
      var box = en.target;
      box.classList.remove('rj-wait'); box.classList.add('rj-go');
      if (box.classList.contains('rj-cards')) box.querySelectorAll('.rj-card').forEach(countUp);
      io.unobserve(box);
    });
  }, { threshold: 0.3, rootMargin: '0px 0px -15% 0px' });
  root.querySelectorAll('.rj-wait').forEach(function (box) { io.observe(box); });
})();
</script>
