# Crack the Code: MIPS Control Signal Explorer

An interactive practice game for **CS3421 (Computer Architecture)**. Students decode the 9 control signals of a single-cycle MIPS datapath, then work out which instruction the CPU is running.

The whole game is one self-contained HTML file. It needs no internet connection, no installation and no account.

---

## How to play

1. Pick a **Mystery** instruction (#1 to #7) at the top of the page.
2. Click each of the 9 signal cards to reveal its value and what it does:
   `ALUSrc`, `ALUop`, `RegWrite`, `RegDst`, `MemToReg`, `MemRead`, `MemWrite`, `Branch`, `Jump`
3. As cards flip, the parts of the datapath that the instruction uses light up.
4. After all 9 cards are flipped, choose which instruction it is from 4 options.
5. The answer screen shows the instruction and a 6-step trace through the datapath (fetch, decode, execute, memory, write-back, PC update), plus one key idea to remember.

**Scoring:** 5 points per card flipped, 20 points for a correct guess. The score resets when a student switches instructions.

**Card colors:**

| Color | Meaning |
|---|---|
| Green | Signal is on (1) |
| Grey | Signal is off (0) |
| Gold | ALU operation |
| Faded | Don't care (×): the value doesn't matter because nothing is written to a register |

---

## Running it

### On a laptop (offline)
Download `cs3421-mips-explorer.html` and double-click it. It opens in any current browser (Chrome, Edge, Firefox, Safari).

### In Canvas: as a download (works at every school)
1. **Files → Upload** and choose `cs3421-mips-explorer.html`.
2. **Modules → + → File**, select the file, then **Add Item** and publish it.
3. Tell students: *"Download this file and open it in your browser."*

### In Canvas: embedded in a page
Canvas removes scripts from its own pages, so the file has to be hosted on a website first, such as GitHub Pages:

1. Create a **public** GitHub repository and upload the game file, renamed to `index.html`.
2. Go to **Settings → Pages**, set the source to the `main` branch, and save. The link looks like `https://yourname.github.io/repo-name/`.
3. In a Canvas Page, open the HTML editor (`</>`) and paste:

   ```html
   <iframe src="https://yourname.github.io/repo-name/" width="100%" height="900" style="border:none;"></iframe>
   ```

4. Check it with **Student View**. Some schools block embedded outside sites. If it shows up blank, use the download option or add the link as an **External URL** module item.

> **Note:** Anyone can read files in a public repository, and the answer key is inside the HTML. You may want to leave this README (which lists the answers below) out of the public repo.

---

## Instructor reference: answer key

| # | Instruction | Format | ALUSrc | ALUop | RegWrite | RegDst | MemToReg | MemRead | MemWrite | Branch | Jump |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `add $rd, $rs, $rt` | R | 0 | R-type (funct 100000) | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 2 | `and $rd, $rs, $rt` | R | 0 | R-type (funct 100100) | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 3 | `lw $rt, offset($rs)` | I | 1 | add | 1 | 0 | 1 | 1 | 0 | 0 | 0 |
| 4 | `sw $rt, offset($rs)` | I | 1 | add | 0 | × | × | 0 | 1 | 0 | 0 |
| 5 | `addi $rt, $rs, imm` | I | 1 | add | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | `beq $rs, $rt, label` | I | 0 | sub | 0 | × | × | 0 | 0 | 1 | 0 |
| 7 | `subi $rt, $rs, imm` | I* | 1 | force sub | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

\* `subi` is **not a real MIPS instruction**. It is included on purpose to test whether students can trace signals for an instruction they haven't memorized. In real MIPS code, you use `addi` with a negative immediate.

Signal values follow the single-cycle datapath in Patterson & Hennessy, *Computer Organization and Design*, Chapter 4.

---

## Adding or changing an instruction

Open the HTML file in a text editor and find `const instructionBank = [`. Each instruction is one object in that list:

```javascript
{
  id: 'or', label: 'or $rd, $rs, $rt', fmt: 'R-format · bitwise OR', color: '#00e5a0',
  answerInstr: 'or $rd, $rs, $rt',
  answerComment: '// $rd ← $rs OR $rt',
  signals: [ /* 9 objects: { name, value, kind, desc, dp } */ ],
  choices: [ /* 4 objects: { text, correct } (exactly one correct: true) */ ],
  correctMatch: '$rs OR $rt',   // text that appears ONLY in the correct choice
  steps: [ /* 6 objects: { n, t } */ ],
  insight: 'One key idea to remember',
}
```

- `kind` is one of `'on'`, `'off'`, `'special'` (ALU operation) or `'dontcare'`.
- `dp` lists the datapath boxes to light up: `dp-regs`, `dp-sext`, `dp-alu`, `dp-dmem`, `dp-wb`.
- `correctMatch` must appear in the correct choice's text and **in no other choice**. Otherwise a wrong answer will highlight two choices as correct.

The picker buttons and mystery numbers update on their own when you add an instruction.

---

## Files

| File | Purpose |
|---|---|
| `cs3421-mips-explorer.html` | The game (rename to `index.html` for GitHub Pages) |
| `README.md` | This guide |
