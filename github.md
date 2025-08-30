<!-- Github and git ko donwload kare  -->

<!-- or VS code ke liye (Git Blame) name ka ik extantion hai vo bhi download karna hai  -->






<!-- ////  github ke kuchh commands hai  github ke set-up ke liye  -->

git config --global user.name "name"      ==  <!-- is command se user name or user ki all information set ho jaye gi-->

git config --global user.email "Bikky@gmail.com"   ==  <!-- is command se user ki email set ho jaye gi-->

git config --global core.editor "code --wait"   ==  <!-- -->
  
git config --global core.autocrlf   ==  <!---->









<!-- vs code me github ko initialize repository karne ke baad files ke icon  -->

U - untracked              -- <!-- is ka matlab hai ki github na to meri file ko track kar raha hai na manege kar raha hai  -->
A - added or staged        -- <!-- is ka matlab hai ki github ko pata chal geya hai ki aasi koi file hai. or use is file ke bare me sari information bhi hai  -->
C - Cammited               -- <!-- is ka matlab hai ki github aab aap ki file ko track kar raha hai. or aab aap ki file ko commit kar raha hai.  or update  vegera notice kar raha hai  -->






git log --oneline   ==  <!-- is command se ham log ko check kar sakte hai or aap ko pata chal jaye ga ki kitne check poits hai -->
git log             ==   <!--  all information of your commits -->

.gitignore   ==  <!-- ager ye file create kare or is file me koi file ka name likhe to github us file ko ignore kare dega or us file ko track nahi karega na hi push kare ga -->




git reset HEAD karne ke 3 options hai 

git reset  --hard HEAD~1   ==  <!-- is command se hum ik step back chale jate hai or vo first commit delete ho jata hai -->









<!-- jab bhi aap ek folder bnaate hai git ko kuchh nahi pata aapke folder ke baare mein, isliye aap wahaan pe git ko initialize karte ho, ab git ko permissions mili hai to git aapke folder ko pehchaanta hai, to ab kyunki git kaam kar sakta hai is folder par ab yahaan par untracked, tracked, modified, staged, and saved checkpoints create kar sakte hai, git kuchh interesting cheeze kar sakta hai jaise ki aap chahe to kisi bhi moment par ye check kar sakte ho aapki kitni files kis stage par hai -->

-> initialize karo
-> check kr skte ho aap konsi file kis stage mein hai -> git status -s
-> check kr skte ho aap kitne saved checkpoints hai -> git log --oneline --graph


git status -s          ==  <!-- is command se hum current status ko check kar sakte hai -->

<!-- git status bataata hai file ke changes ke baare mein and uske stage ke bare me, before commit or after commit.  -->


git log --oneline                   ==    <!-- is se ye pata chal ta hai ki kitne save poits hai  -->

git log                             ==    <!-- save poits ki all information  -->

git log --oneline --graph          ==     <!-- pura ka pura workflow dekh sakte ho  --> 












<!-- jab aap kisi branch mein kaam kr rhe ho and aapne kuchh code likha hai and aapne us code ko commit nahi kiya hai, aur aap doosri branch mein jaane ki koshish krte ho to git aapko bolta hai ki bhai saved nahi changes delete ho jaayenge hum chahe to un changes ko delete hone yaa fir un changes ko draft kr sakte hai, jab bhi draft karege to wo changes naa hi delete honge na hi add honge but beech mein kahi dale rahege fir aap us branch mein jab waapas aaye to wo changes waapas se apply kr sakte ho -->


git switch -c name-of-branch   ==  <!-- is command se hum branch create kar sakte hai or us me enter bhi ho jaye ge -->

git stash                       ==  <!-- is command se hum current changes ko stash kar sakte hai or kina commit kiye hai kisi bhi brash par switch kar sakte hai  -->












