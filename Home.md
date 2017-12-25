<h1>CSS Color Arrays Wiki</h1>
<p>Hey guys and gals this is the wiki for the CSS color arrays page that I made to help out anyone who made need this as I did at some point in order to save you some time on having to write some really lengthy tedious code. Plus I love to write markup and code so it helps me out as well with experience and learning to help you folks out by writing small sites like this. Below you'll find a detailed outline of the site for you to thumb through or use as a reference.</p>

<h2>Project Description</h2>
<p>I was working on a project recently and I needed all of the CSS color names inside of an array to use in an event handler. The project was a color picker that I was writing only in Javascript, so what I did was go to the <a href="https://www.w3schools.com/cssref/css_colors.asp">W3Schools CSS Colors page</a> and I just went down the list manually indexing each value in the list of colors. It could've been worse as CSS doesn't have a ridiculously huge amount of colors, but it was extremely tedious regardless. This site came to me as I was indexing the array. I got the idea to display the array on a small page for other people to use on GitHub. While I was at it I decided to also make 2 more arrays of all of the rgb and hex values as well to give the page a bit more content.</p>
<p>Once I got all of the arrays indexed I copied and pasted them multiple times and decided to change the syntax of the copies to fit other languages instead of having JavaScript on it's own.</p>
<p>The color picker I was working on became the the color picker that I built into this site to go along with the arrays. The color picker only consists of CSS built-in colors. Maybe in the future I'll add more palettes.</p>
 

<h2>Project Structure</h2>

<h3>Description</h3>
<p>CSS Color Arrays consists of 2 main sub-pages - <em>css-color-arrays.html</em> and <em>css-color-grid.html</em>, as well as a home page to house them in - <em>index.html</em>. Each sub-page and the home page have there corresponding css files which are all linked in the header of the home page(<em>index.html</em>). These files are <em>index.css</em>, <em>css-color-arrays.css</em> and <em>css-color-grid.css</em>. The page uses a few small external scripts I made that handle 2 small tasks. The first script is located in <em>rerun-prism-highlight.js</em> which is required for syntax highlighting of the code blocks and the second handles the home page <em>.navbar .nav-link onclick</em> events which use AJAX to fill the home pages body content with the 2 sub-pages body content. Below is a representation of the projects directory tree:</p>

<dl>
    <dt>CSS-Color-Arrays/</dt>
    <dd>- .git</dd>
    <dd>
        <dl>
            <dt>- <strong>css/</strong></dt>
            <dd>- css-color-arrays.css</dd>
            <dd>- css-color-grid.css</dd>
            <dd>- globals.css</dd>
            <dd>- index.css</dd>
        </dl>
    </dd>
    <dd>
        <dl>
            <dt>- <strong>css-color-value-arrays/</strong></dt>
            <dd>- java.txt</dd>
            <dd>- javascript.txt</dd>
            <dd>- php.txt</dd>
            <dd>- python.txt</dd>
        </dl>
    <dd>
    <dd>
        <dl>
            <dt>- <strong>docs/</strong></dt>
            <dd>- LICENSE</dd>
            <dd>- README.md</dd>
            <dd>- site-color-scheme.txt</dd>
        </dl>
    <dd>
    <dd>
        <dl>
            <dt>- <strong>js/</strong></dt>
            <dd>- css-color-grid.js</dd>
            <dd>- rerun-prism-highlight.js</dd>
            <dd>- sub-page-switch.js</dd>
        </dl>
    </dd>
    <dd>
        <dl>
            <dt>- <strong>res/</strong></dt>
        </dl>
    </dd>
    <dd>
        <dl>
            <dt>- <strong>vendor/</strong></dt>
            <dd>
                <dl>
                    <dt>- prism/</dt>
                    <dd>- prism.css</dd>
                    <dd>- prism.js</dd>
                </dl>
            </dd>
        </dl>
    </dt>
    <dd>- .gitignore</dt>
    <dd>- css-color-arrays.html</dd>
    <dd>- css-color-grid.html</dd>
    <dd>- index.html</dd>
</dl>

