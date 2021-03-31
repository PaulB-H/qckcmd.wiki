<p>Welcome to the qckcmd <strike>wiki</strike> scratchpad!</p>
<p>I am using this space for readme driven development</p>
<sup><a href="https://tom.preston-werner.com/2010/08/23/readme-driven-development.html" target="_blank">Tom Preston-Werner - readme driven development</a></sup>

<hr />

<h1>VS Code</h1>

<p>Alt+B
  <BLOCKQUOTE>
    Opens current file in browser (with open in browser extension)
  </BLOCKQUOTE>
</p>

<p>Ctrl+Shift+[
  <BLOCKQUOTE>
    Fold (collapse) region | editor.fold
  </BLOCKQUOTE>
</p>

<p>Ctrl+Shift+]
  <BLOCKQUOTE>
    Unfold (uncollapse) region | editor.unfold
  </BLOCKQUOTE>
</p>

```diff

- Red                            
+ Green                          
! Orange                         
# Gray                           
@@         Bold Purple         @@


! Note 
For the following commands, keep Ctrl held but press the other keys one after another!

```

<p>Ctrl+K Ctrl+[
  <BLOCKQUOTE>
    Fold (collapse) all subregions | editor.foldRecursively
  </BLOCKQUOTE>
</p>
   
<p>Ctrl+K Ctrl+]
  <BLOCKQUOTE>
    Unfold (uncollapse) all subregions  | editor.unfoldRecursively
  </BLOCKQUOTE>
</p>

<p>Ctrl+K Ctrl+0   
  <BLOCKQUOTE>
    Fold (collapse) all regions |  editor.foldAll
  </BLOCKQUOTE>
</p>

   
<p>Ctrl+K Ctrl+J   
  <BLOCKQUOTE>
    Unfold (uncollapse) all regions |  editor.unfoldAll
  </BLOCKQUOTE>
</p>

<a href="https://stackoverflow.com/questions/39718412/visual-studio-code-keyboard-shortcuts-expand-collapse-all" target="_blank">stackoverflow.com/questions/39718412</a>

<a href="https://code.visualstudio.com/docs/getstarted/keybindings" target="_blank">visualstudio.com/docs/getstarted/keybindings</a>

<a href="https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf" target="_blank">visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf</a>

<hr />

<h1>Git</h1>

git init

<p>git add .
  <BLOCKQUOTE>
    Add all saved files to next commit
  </BLOCKQUOTE>
</p>

<p>git add filepath/filename
  <BLOCKQUOTE>
    Add specific file(s) to next commit
  </BLOCKQUOTE>
</p>

<p>git add -p
  <BLOCKQUOTE>
    Lets you submit chunks even within a certian file.<br />
    You can also break up chunks into smaller parts, to a certain limit.
  </BLOCKQUOTE>
</p>

<p>
git commit -m "subject" -m "extended message"
  <BLOCKQUOTE>
    |----------------- Subject message this long only! -----------------|
  </BLOCKQUOTE>
</p>

<hr />

<h1>GitHub CLI</h1>
gh repo create


<h1>Heroku CLI</h1>
heroku create

<h1>SSH</h1>
ssh username@ipaddress

<h1>Ubuntu</h1>

apt get update && apt get upgrade

ls

cd

mkdir

su
  switch user

adduser username

usermod -aG sudo username


UFW

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw deny http
sudo ufw allow ssh
sudo ufw enable

sudo ufw status verbose

nodemon
concurrently
pm2
nginx

