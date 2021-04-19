# Vi Keybinds from official docs

## DESCRIPTION

The following gives the uses the editor makes of each character. The
characters are presented in their order in the ASCII character set: Control
characters come first, then most special characters, then the digits, upper
and then lower case characters. For each character we tell a meaning it has
as a command and any meaning it has during an insert. If it has only meaning
as a command, then only this is discussed. Section numbers in parentheses
indicate where the character is discussed in ''An Introduction to Display
Editing with Vi''; a 'f' after the section number means that the character is
mentioned in a footnote.

## Keybinds
<table>
    <thead>
        <tr>
            <td>Key</td>
            <td>Description</td>
            <td>Status</td>
        </tr>
    </thead>
    <tbody>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b></b>
                <font size="-1">SPACE</font><b></b>
            </td>
            <td valign="bottom">Same as <b>right arrow</b>(see <b>l</b>). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>!</b></td>
            <td valign="bottom">An operator, which processes lines from the buffer with reformatting commands. Follow
                <b>!</b>with the object to be processed, and then the command name terminated by <font size="-1">CR
                </font>. Doubling <b>!</b>and preceding it by a count causes count lines to be filtered; otherwise the
                count is passed on to the object after the <b>!</b>. Thus <b>2!}</b><i>fmt</i>
                <font size="-1">CR</font>reformats the next two paragraphs by running them through the program
                <i>fmt</i>. If working on <font size="-1">LISP</font>, the command <b>!%</b><i>grind</i>
                <font size="-1">CR</font>, given at the beginning of a function, will run the text of the function
                through the <font size="-1">LISP</font>grinder (6.7, 7.3). To read a file or the output of a command
                into the buffer <b>:r</b>(7.3) can be used. To simply execute a command, <b>:!</b>(7.3). Precedes a
                named buffer specification. There are named buffers <b>1-9</b> used for saving deleted text and named
                buffers <b>a-z</b>into which the user can place text (4.3, 6.3)
            </td>
            <td>❌</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>#</b></td>
            <td valign="bottom">The macro character which, when followed by a number, will substitute for a function key
                on terminals without function keys (6.9). In input mode, if this is the erase character, it will delete
                the last character typed in input mode, and must be preceded with a <b>\</b> to insert it, since it
                normally backs over the last input character.
            </td>
            <td>❌</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>$</b></td>
            <td valign="bottom">Moves to the end of the current line. If the <b>list</b> option is set, then the end of
                each line will be shown by printing a <b>$</b>after the end of the displayed text in the line. Given a
                count, advances to the count'th following end of line; thus <b>2$</b>advances to the end of the
                following line. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>%</b></td>
            <td valign="bottom">Moves to the parenthesis or brace <b>{}</b>which balances the parenthesis or brace at
                the current cursor position. </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>&amp;</b></td>
            <td valign="bottom">A synonym for <b>:&amp;</b>
                <font size="-1">CR</font>, by analogy with the <i>ex</i><b>&amp;</b>command.
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>´</b></td>
            <td valign="bottom">When followed by a <b>´</b>returns to the previous context at the beginning of a line.
                The previous context is set whenever the current line is moved in a non-relative way. When followed by a
                letter <b>a</b>-<b>z</b>, returns to the line which was marked with this letter with a <b>m</b>command,
                at the first non-white character in the line. (2.2, 5.3). When used with an operator such as <b>d</b>,
                the operation takes place over complete lines; if <b>`</b>is used, the operation takes place from the
                exact marked place to the current cursor position within the line. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>(</b></td>
            <td valign="bottom">Retreats to the beginning of a sentence, or to the beginning of a <font size="-1">LISP
                </font>s-expression if the <i>lisp</i>option is set. A sentence ends at a <b>. !</b>or <b>?</b>which is
                followed by either the end of a line or by two spaces. Any number of closing <b>) ] "</b>and
                <b>´</b>characters may appear after the <b>. !</b>or <b>?</b>, and before the spaces or end of line.
                Sentences also begin at paragraph and section boundaries (see <b>{</b>and <b>[[</b>below). A count
                advances that many sentences (4.2, 6.8). </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>)</b></td>
            <td valign="bottom">Advances to the beginning of a sentence. A count repeats the effect. See <b>(</b>above
                for the definition of a sentence (4.2, 6.8).
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>*</b></td>
            <td valign="bottom">Unused. (Vi-Delphi: used for search forward word at cursor) </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>+</b></td>
            <td valign="bottom">Same as <font size="-1">CR</font>when used as a command. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>,</b></td>
            <td valign="bottom">Reverse of the last <b>f F t</b>or <b>T</b>command, looking the other way in the current
                line. Especially useful after hitting too many <b>;</b>characters. A count repeats the search. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>-</b></td>
            <td valign="bottom">Retreats to the previous line at the first non-white character. This is the inverse of
                <b>+</b>and <font size="-1">RETURN</font>. If the line moved to is not on the screen, the screen is
                scrolled, or cleared and redrawn if this is not possible. If a large amount of scrolling would be
                required the screen is also cleared and redrawn, with the current line at the center (2.3). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>.</b></td>
            <td valign="bottom">Repeats the last command which changed the buffer. Especially useful when deleting words
                or lines; the user can delete some words/lines and then hit <b>.</b>to delete more and more words/lines.
                Given a count, it passes it on to the command being repeated. Thus after a <b>2dw</b>, <b>3.</b>deletes
                three words (3.3, 6.3, 7.2, 7.4). </td>
            <td>Testing</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>/</b></td>
            <td valign="bottom">Reads a string from the last line on the screen, and scans forward for the next
                occurrence of this string. The normal input editing sequences may be used during the input on the bottom
                line; an returns to command state without ever searching. The search begins when the user hits <font
                    size="-1">CR</font>to terminate the pattern; the cursor moves to the beginning of the last line to
                indicate that the search is in progress; the search may then be terminated with a <font size="-1">DEL
                </font>or <font size="-1">RUB</font>, or by backspacing when at the beginning of the bottom line,
                returning the cursor to its initial position. Searches normally wrap end-around to find a string
                anywhere in the buffer. </td>
        </tr>
        <tr valign="top">
            <td width="6%"></td>
            <td>When used with an operator the enclosed region is normally affected. By mentioning an offset from the
                line matched by the pattern the user can force whole lines to be affected. To do this a pattern with a
                closing a closing <b>/</b>and then an offset <b>+</b><i>n</i>or <b>-</b><i>n</i>must be given. </td>
        </tr>
        <tr valign="top">
            <td width="6%"></td>
            <td>To include the character <b>/</b>in the search string, it must be escaped with a preceding <b>\</b>. A
                <b>^</b>at the beginning of the pattern forces the match to occur at the beginning of a line only; this
                speeds the search. A <b>$</b>at the end of the pattern forces the match to occur at the end of a line
                only. More extended pattern matching is available, see section 7.4; unless <b>nomagic</b>ist set in the
                <i>.exrc</i> file the user will have to preceed the characters <b>. [ *</b>and <b>~</b>in the search
                pattern with a <b>\</b>to get them to work as one would naively expect (1.6, 2.2, 6.1, 7.2, 7.4). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>0</b></td>
            <td valign="bottom">Moves to the first character on the current line. Also used, in forming numbers, after
                an initial <b>1</b>-<b>9</b>. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>1-9</b></td>
            <td valign="bottom">Used to form numeric arguments to commands (2.3, 7.2). </td>
            <td>✅</td>
        </tr>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>:</b></td>
            <td valign="bottom">A prefix to a set of commands for file and option manipulation and escapes to the
                system. Input is given on the bottom line and terminated with an <font size="-1">CR</font>, and the
                command then executed. The user can return to where he was by hitting <font size="-1">DEL</font>or <font
                    size="-1">RUB</font>if he hit <b>:</b>accidentally (see <i>ex</i>(1) and primarily 6.2 and 7.3).
            </td>
            <td>❌</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>;</b></td>
            <td valign="bottom">Repeats the last single character find which used <b>f F t</b>or <b>T</b>. A count
                iterates the basic scan (4.1). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>&lt;</b></td>
            <td valign="bottom">An operator which shifts lines left one <i>shiftwidth</i>, normally 8 spaces. Like all
                operators, affects lines when repeated, as in <b>&lt;&lt;</b>. Counts are passed through to the basic
                object, thus <b>3&lt;&lt;</b>shifts three lines (6.6, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>=</b></td>
            <td valign="bottom">Reindents line for <font size="-1">LISP</font>, as though they were typed in with
                <i>lisp</i>and <i>autoindent</i>set (6.8). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>&gt;</b></td>
            <td valign="bottom">An operator which shifts lines right one <i>shiftwidth</i>, normally 8 spaces. Affects
                lines when repeated as in <b>&gt;&gt;</b>. Counts repeat the basic object (6.6, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>?</b></td>
            <td valign="bottom">Scans backwards, the opposite of <b>/</b>. See the <b>/</b>description above for details
                on scanning (2.2, 6.1, 7.4). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>@</b></td>
            <td valign="bottom">A macro character (6.9). If this is the kill character, it must be escaped with a \ to
                type it in during input mode, as it normally backs over the input given on the current line (3.1, 3.4,
                7.5). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>A</b></td>
            <td valign="bottom">Appends at the end of line, a synonym for <b>$a</b>(7.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>B</b></td>
            <td valign="bottom">Backs up a word, where words are composed of non-blank sequences, placing the cursor at
                the beginning of the word. A count repeats the effect (2.4). </td>
            <td></td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>C</b></td>
            <td valign="bottom">Changes the rest of the text on the current line; a synonym for <b>c$</b>. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>D</b></td>
            <td valign="bottom">Deletes the rest of the text on the current line; a synonym for <b>d$</b>. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>E</b></td>
            <td valign="bottom">Moves forward to the end of a word, defined as blanks and non-blanks, like <b>B</b>and
                <b>W</b>. A count repeats the effect. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>F</b></td>
            <td valign="bottom">Finds a single following character, backwards in the current line. A count repeats this
                search that many times (4.1). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>G</b></td>
            <td valign="bottom">Goes to the line number given as preceding argument, or the end of the file if no
                preceding count is given. The screen is redrawn with the new current line in the center if necessary
                (7.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>H</b></td>
            <td valign="bottom"><b>Home arrow</b>. Homes the cursor to the top line on the screen. If a count is given,
                then the cursor is moved to the count'th line on the screen. In any case the cursor is moved to the
                first non-white character on the line. If used as the target of an operator, full lines are affected
                (2.3, 3.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>I</b></td>
            <td valign="bottom">Inserts at the beginning of a line; a synonym for <b>^i</b>. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>J</b></td>
            <td valign="bottom">Joins together lines, supplying appropriate white space: one space between words, two
                spaces after a <b>.</b>, and no spaces at all if the first character of the joined on line is <b>)</b>.
                A count causes that many lines to be joined rather than the default two (6.5, 7.1f). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>K</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>L</b></td>
            <td valign="bottom">Moves the cursor to the first non-white character of the last line on the screen. With a
                count, to the first non-white of the count'th line from the bottom. Operators affect whole lines when
                used with <b>L</b>(2.3). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>M</b></td>
            <td valign="bottom">Moves the cursor to the middle line on the screen, at the first non-white position on
                the line (2.3). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>N</b></td>
            <td valign="bottom">Scans for the next match of the last pattern given to <b>/</b>or <b>?</b>, but in the
                reverse direction; this is the reverse of <b>n</b>. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>O</b></td>
            <td valign="bottom">Opens a new line above the current line and inputs text there up to an <font size="-1">
                    ESC</font>. A count can be used on dumb terminals to specify a number of lines to be opened; this is
                generally obsolete, as the <i>slowopen</i>option works better (3.1). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>P</b></td>
            <td valign="bottom">Puts the last deleted text back before/above the cursor. The text goes back as whole
                lines above the cursor if it was deleted as whole lines. Otherwise the text is inserted between the
                characters before and at the cursor. May be preceded by a named buffer specification <b>"</b><i>x</i>to
                retrieve the contents of the buffer; buffers <b>1</b>-<b>9</b>contain deleted material, buffers
                <b>a</b>-<b>z</b>are available for general use (6.3). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>Q</b></td>
            <td valign="bottom">Quits from <i>vi</i>to <i>ex</i>command mode. In this mode, whole lines form commands,
                ending with a <font size="-1">RETURN</font>. One can give all the <b>:</b>commands; the editor supplies
                the <b>:</b>as a prompt (7.7). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>R</b></td>
            <td valign="bottom">Replaces characters on the screen with characters typed (overlay fashion). Terminates
                with an <font size="-1">ESC</font>. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>S</b></td>
            <td valign="bottom">Changes whole lines, a synonym for <b>cc</b>. A count substitutes for that many lines.
                The lines are saved in the numeric buffers, and erased on the screen before the substitution begins.
            </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>T</b></td>
            <td valign="bottom">Takes a single following character, locates the character before the cursor in the
                current line, and places the cursor just after that character. A count repeats the effect. Most useful
                with operators such as <b>d</b>(4.1). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>U</b></td>
            <td valign="bottom">Restores the current line to its state before the user started changing it (3.5). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>V</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>W</b></td>
            <td valign="bottom">Moves forward to the beginning of a word in the current line, where words are defined as
                sequences of blank/non-blank characters. A count repeats the effect (2.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>X</b></td>
            <td valign="bottom">Deletes the character before the cursor. A count repeats the effect, but only characters
                on the current line are deleted. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>Y</b></td>
            <td valign="bottom">Yanks a copy of the current line into the unnamed buffer, to be put back by a later
                <b>p</b>or <b>P</b>; a very useful synonym for <b>yy</b>. A count yanks that many lines. May be preceded
                by a buffer name to put lines in that buffer (7.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>ZZ</b></td>
            <td valign="bottom">Exits the editor. (Same as <b>:x</b>
                <font size="-1">CR</font>.) If any changes have been made, the buffer is written out to the current
                file. Then the editor quits.
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>[[</b></td>
            <td valign="bottom">Backs up to the previous section boundary. A section begins at each macro in the
                <i>sections</i>option, normally a '.NH' or '.SH' and also at lines which which start with a formfeed
                <b>^L</b>. Lines beginning with <b>{</b>also stop <b>[[</b>; this makes it useful for looking backwards,
                a function at a time, in C programs. If the option <i>lisp</i>is set, stops at each <b>(</b>at the
                beginning of a line, and is thus useful for moving backwards at the top level <font size="-1">LISP
                </font>objects. (4.2, 6.1, 6.6, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>\</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>]]</b></td>
            <td valign="bottom">Forward to a section boundary, see <b>[[</b>for a definition (4.2, 6.1, 6.6, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^</b></td>
            <td valign="bottom">Moves to the first non-white position on the current line (4.4). </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>_</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>`</b></td>
            <td valign="bottom">When followed by a <b>`</b>returns to the previous context. The previous context is set
                whenever the current line is moved in a non-relative way. When followed by a letter <b>a</b>-<b>z</b>,
                returns to the position which was marked with this letter with a <b>m</b>command. When used with an
                operator such as <b>d</b>, the operation takes place from the exact marked place to the current position
                within the line; if using <b>´</b>, the operation takes place over complete lines (2.2, 5.3). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>a</b></td>
            <td valign="bottom">Appends arbitrary text after the current cursor position; the insert can continue onto
                multiple lines by using <font size="-1">RETURN</font>within the insert. A count causes the inserted text
                to be replicated, but only if the inserted text is all on one line. The insertion terminates with an
                <font size="-1">ESC</font>(3.1, 7.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>b</b></td>
            <td valign="bottom">Backs up to the beginning of a word in the current line. A word is a sequence of
                alphanumerics, or a sequence of special characters. A count repeats the effect (2.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>c</b></td>
            <td valign="bottom">An operator which changes the following object, replacing it with the following input
                text up to an <font size="-1">ESC</font>. If more than part of a single line is affected, the text which
                is changed away is saved in the numeric named buffers. If only part of the current line is affected,
                then the last character to be changed away is marked with a <b>$</b>. A count causes that many objects
                to be affected, thus both <b>3c)</b>and <b>c3)</b>change the following three sentences (7.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>d</b></td>
            <td valign="bottom">An operator which deletes the following object. If more than part of a line is affected,
                the text is saved in the numeric buffers. A count causes that many objects to be affected; thus
                <b>3dw</b>is the same as <b>d3w</b>(3.3, 3.4, 4.1, 7.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>e</b></td>
            <td valign="bottom">Advances to the end of the next word, defined as for <b>b</b>and <b>w</b>. A count
                repeats the effect (2.4, 3.1). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>f</b></td>
            <td valign="bottom">Finds the first instance of the next character following the cursor on the current line.
                A count repeats the find (4.1). </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>g</b></td>
            <td valign="bottom">Unused. <p>Arrow keys <b>h</b>, <b>j</b>, <b>k</b>, <b>l</b>, and <b>H</b>. </p>
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>h</b></td>
            <td valign="bottom"><b>Left arrow .</b>Moves the cursor one character to the left. Like the other arrow
                keys, either <b>h</b>, the <b>left arrow</b>key, or one of the synonyms (<b>^H</b>) has the same effect.
                A count repeats the effect (3.1, 7.5). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>i</b></td>
            <td valign="bottom">Inserts text before the cursor, otherwise like <b>a</b>(7.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>j</b></td>
            <td valign="bottom"><b>Down arrow .</b>Moves the cursor one line down in the same column. If the position
                does not exist, <i>vi</i>comes as close as possible to the same column. Synonyms include
                <b>^J</b>(linefeed) and <b>^N .</b></td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>k</b></td>
            <td valign="bottom"><b>Up arrow .</b>Moves the cursor one line up. <b>^P</b>is a synonym. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>l</b></td>
            <td valign="bottom"><b>Right arrow .</b>Moves the cursor one character to the right. <font size="-1">SPACE
                </font>is a synonym. </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>m</b></td>
            <td valign="bottom">Marks the current position of the cursor in the mark register which is specified by the
                next character <b>a</b>-<b>z</b>. The user can return to this position or use it with an operator using
                <b>`</b>or <b>´</b>(5.3). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>n</b></td>
            <td valign="bottom">Repeats the last <b>/</b>or <b>?</b>scanning commands (2.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>o</b></td>
            <td valign="bottom">Opens new lines below the current line; otherwise like <b>O</b>(3.1). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>p</b></td>
            <td valign="bottom">Puts text after/below the cursor; otherwise like <b>P</b>(6.3). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>q</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>r</b></td>
            <td valign="bottom">Replaces the single character at the cursor with a single character typed. The new
                character may be a <font size="-1">RETURN</font>; this is the easiest way to split lines. A count
                replaces each of the following count characters with the single character given; see <b>R</b>above which
                is the more usually useful iteration of <b>r</b>(3.2). </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>s</b></td>
            <td valign="bottom">Changes the single character under the cursor to the text which follows up to an <font
                    size="-1">ESC</font>; given a count, that many characters from the current line are changed. The
                last character to be changed is marked with <b>$</b>as in <b>c</b>(3.2). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>t</b></td>
            <td valign="bottom">Advances the cursor upto the character before the next character typed. Most useful with
                operators such as <b>d</b>and <b>c</b>to delete the characters up to a following character. One can use
                <b>.</b>to delete more if this doesn't delete enough the first time (4.1). </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>u</b></td>
            <td valign="bottom">Undoes the last change made to the current buffer. If repeated, will alternate between
                these two states, thus is its own inverse. When used after an insert which inserted text on more than
                one line, the lines are saved in the numeric named buffers (3.5). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>v</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>w</b></td>
            <td valign="bottom">Advances to the beginning of the next word, as defined by <b>b</b>(2.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>x</b></td>
            <td valign="bottom">Deletes the single character under the cursor. With a count deletes deletes that many
                characters forward from the cursor position, but only on the current line (6.5). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>y</b></td>
            <td valign="bottom">An operator, yanks the following object into the unnamed temporary buffer. If preceded
                by a named buffer specification, <b>"</b><i>x</i>, the text is placed in that buffer also. Text can be
                recovered by a later <b>p</b>or <b>P</b>(7.4). </td>
            <td>✅</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>z</b></td>
            <td valign="bottom">Redraws the screen with the current line placed as specified by the following character:
                <font size="-1">RETURN</font>specifies the top of the screen, <b>.</b>the center of the screen, and
                <b>-</b>at the bottom of the screen. A count may be given after the <b>z</b>and before the following
                character to specify the new screen size for the redraw. A count before the <b>z</b>gives the number of
                the line to place in the center of the screen instead of the default current line. (5.4) </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>{</b></td>
            <td valign="bottom">Retreats to the beginning of the beginning of the preceding paragraph. A paragraph
                begins at each macro in the <i>paragraphs</i>option, normally '.IP', '.LP', '.PP', '.QP' and '.bp'. A
                paragraph also begins after a completely empty line, and at each section boundary (see <b>[[</b>above)
                (4.2, 6.8, 7.6). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>|</b></td>
            <td valign="bottom">Places the cursor on the character in the column specified by the count (7.1, 7.2).
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>}</b></td>
            <td valign="bottom">Advances to the beginning of the next paragraph. See <b>{</b>for the definition of
                paragraph (4.2, 6.8, 7.6). </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>~</b></td>
            <td valign="bottom">Switches the case of the given count of characters starting from the current cursor
                position to the end of the current line. Non-alphabetic characters remain unchanged. </td>
            <td>Planned</td>
        </tr>
        <tr valign="top">
            <td colspan="2"><b>^?&nbsp;(<font size="-1"></font></b>
                <font size="-1">DEL<b></b></font><b>)</b>
            </td>
        </tr>
        <tr valign="top">
            <td width="6%">&nbsp;</td>
            <td>Interrupts the editor, returning it to command accepting state (1.6, 7.5). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^@</b></td>
            <td valign="bottom"># ### Not a command character. If typed as the first character of an insertion it is
                replaced with the last text inserted, and the insert terminates. Only 128 characters are saved from the
                last insert; if more characters were inserted the mechanism is not available. A <b>^@</b>cannot be part
                of the file due to the editor implementation (7.5f). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^A</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^B</b></td>
            <td valign="bottom">Backward window. A count specifies repetition. Two lines of continuity are kept if
                possible (2.1, 6.1, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^C</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^D</b></td>
            <td valign="bottom">As a command, scrolls down a half-window of text. A count gives the number of (logical)
                lines to scroll, and is remembered for future <b>^D</b>and <b>^U</b>commands (2.1, 7.2). During an
                insert, backtabs over <i>autoindent</i>white space at the beginning of a line (6.6, 7.5); this white
                space cannot be backspaced over. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^E</b></td>
            <td valign="bottom">Exposes one more line below the current screen in the file, leaving the cursor where it
                is if possible. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^F</b></td>
            <td valign="bottom">Forward window. A count specifies repetition. Two lines of continuity are kept if
                possible (2.1, 6.1, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^G</b></td>
            <td valign="bottom">Equivalent to <b>:f</b>
                <font size="-1">CR</font>, printing the current file, whether it has been modified, the current line
                number and the number of lines in the file, and the percentage of the way through the file.
            </td>
        </tr>
        <tr valign="top">
            <td colspan="2"><b>^H (</b>
                <font size="-1">BS</font><b>)</b>
            </td>
        </tr>
        <tr valign="top">
            <td width="6%">&nbsp;</td>
            <td>Same as <b>left arrow</b>. (See <b>h</b>). During an insert, eliminates the last input character,
                backing over it but not erasing it; it remains so the user can see what he typed if he wishes to type
                something only slightly different (3.1, 7.5). </td>
        </tr>
        <tr valign="top">
            <td colspan="2"><b>^I&nbsp;(</b>
                <font size="-1">TAB</font><b>)</b>
            </td>
        </tr>
        <tr valign="top">
            <td width="6%">&nbsp;</td>
            <td>Not a command character. When inserted it prints as some number of spaces. When the cursor is at a tab
                character it rests at the last of the spaces which represent the tab. The spacing of tabstops is
                controlled by the <i>tabstop</i>option (4.1, 6.6). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^J&nbsp;(</b>
                <font size="-1">LF</font><b>)</b>
            </td>
            <td valign="bottom">Same as <b>down arrow</b>(see <b>j</b>). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^K</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^L</b></td>
            <td valign="bottom">The <font size="-1">ASCII</font>formfeed character, this causes the screen to be cleared
                and redrawn. This is useful after a transmission error, if characters typed by a program other than the
                editor scramble the screen, or after output is stopped by an interrupt (5.4, 7.2f). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^M&nbsp;(</b>
                <font size="-1">CR</font><b>)</b>
            </td>
            <td valign="bottom">A carriage return advances to the next line, at the first non-white position in the
                line. Given a count, it advances that many lines (2.3). During an insert, a <font size="-1">CR</font>
                causes the insert to continue onto another line (3.1). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^N</b></td>
            <td valign="bottom">Same as <b>down arrow</b>(see <b>j</b>). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^O</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^P</b></td>
            <td valign="bottom">Same as <b>up arrow</b>(see <b>k</b>). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^Q</b></td>
            <td valign="bottom">Not a command character. In input mode, <b>^Q</b>quotes the next character, the same as
                <b>^V ,</b>except that some teletype drivers will eat the <b>^Q</b>so that the editor never sees it.
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^R</b></td>
            <td valign="bottom">Redraws the current screen, eliminating logical lines not corresponding to physical
                lines (lines with only a single @ character on them). On hardcopy terminals in <i>open</i>mode, retypes
                the current line (5.4, 7.2, 7.8). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^S</b></td>
            <td valign="bottom">Unused. Some teletype drivers use <b>^S</b>to suspend output until <b>^Q is pressed.</b>
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^T</b></td>
            <td valign="bottom">Not a command character. During an insert, with <i>autoindent</i>set and at the
                beginning of the line, inserts <i>shiftwidth</i>white space. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^U</b></td>
            <td valign="bottom">Scrolls the screen up, inverting <b>^D</b>which scrolls down. Counts work as they do for
                <b>^D</b>, and the previous scroll amount is common to both. On a dumb terminal, <b>^U</b>will often
                necessitate clearing and redrawing the screen further back in the file (2.1, 7.2). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^V</b></td>
            <td valign="bottom">Not a command character. In input mode, quotes the next character so that it is possible
                to insert non-printing and special characters into the file (4.2, 7.5). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^W</b></td>
            <td valign="bottom">Not a command character. During an insert, backs up as <b>b</b>would in command mode;
                the deleted characters remain on the display (see <b>^H</b>) (7.5). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^X</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^Y</b></td>
            <td valign="bottom">Exposes one more line above the current screen, leaving the cursor where it is if
                possible. (No mnemonic value for this key; however, it is next to <b>^U</b>which scrolls up a bunch.)
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^Z</b></td>
            <td valign="bottom">If supported by the Unix system, stops the editor, exiting to the top level shell. Same
                as <b>:stop</b>
                <font size="-1">CR</font>. Otherwise, unused.
            </td>
        </tr>
        <tr valign="top">
            <td colspan="2"><b>^[&nbsp;(</b>
                <font size="-1">ESC</font><b>)</b>
            </td>
        </tr>
        <tr valign="top">
            <td width="6%">&nbsp;</td>
            <td>Cancels a partially formed command, such as a <b>z</b>when no following character has yet been given;
                terminates inputs on the last line (read by commands such as <b>: /</b>and <b>?</b>); ends insertions of
                new text into the buffer. If an <font size="-1">ESC</font>is given when quiescent in command state, the
                editor rings the bell or flashes the screen. The user can thus hit <font size="-1">ESC</font>if he
                doesn't know what is happening till the editor rings the bell. If the user doesn't know whether he is in
                insert mode he can type <font size="-1">ESC</font><b>a</b>, and then material to be input; the material
                will be inserted correctly whether or not he was in insert mode when he started (1.6, 3.1, 7.5). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^\</b></td>
            <td valign="bottom">Unused. </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^]</b></td>
            <td valign="bottom">Searches for the word which is after the cursor as a tag. Equivalent to typing
                <b>:ta</b>, this word, and then a <font size="-1">CR</font>. Mnemonically, this command is '' right to''
                (7.3). </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^^</b></td>
            <td valign="bottom">Equivalent to <b>:e #</b>
                <font size="-1">CR</font>, returning to the previous position in the last edited file, or editing a file
                which the user specified if he got a 'No write since last change diagnostic' and does not want to have
                to type the file name again (7.3). (The user has to do a <b>:w</b>before <b>^^</b>will work in this
                case. If he does not wish to write the file he should do <b>:e!&nbsp;#</b>
                <font size="-1">CR</font>instead.)
            </td>
        </tr>
        <tr valign="top">
            <td width="6%" nowrap="nowrap"><b>^_</b></td>
            <td valign="bottom">Unused. Reserved as the command character for the Tektronix 4025 and 4027 terminal.
            </td>
        </tr>
    </tbody>
</table>
</p>

## AUTHOR
<blockquote>William Joy. <p>Mark Horton added macros to <i>visual</i>mode and was maintaining version 3. </p>
    <p>This version incorporates changes by Gunnar Ritter. </p>
</blockquote>