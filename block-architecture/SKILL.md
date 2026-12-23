---
name: block-architecture
description: Block architecture - how to structure a program as blocks with facades, side-effect-free logic and tests on fakes. Use before writing the first code of a new program, service or app, when adding or changing code in a repo that has a block map (BLOCKS.md), or when the user asks to split code into blocks ("architektura blokowa", "podziel na bloki").
---

# Block architecture

Build every program as a set of **blocks**: units with a small, explicit public
surface, wired together in one place, with business logic kept free of I/O. The
structure is recursive: the inside of a large block is built from blocks too.

The main payoff is tests: almost all of them run in memory, so they are fast
enough to write in large numbers and run after every change. The second is
locality: a change lands inside one block, and understanding the rest of the
program takes reading facades, not implementations.

These are guidelines for the structure of a program in any stack. How it handles
transactions, failures and long-running processes depends on what the program
does and what its author wants, so settle that per program.

## Vocabulary

- **Block**: a namespace (package, module, directory, crate) with one
  responsibility, split into a public surface and an `internal` part.
- **Facade**: the interface through which other blocks use the block. Together
  with its factory and the types it exposes, it forms the public surface.
- **Factory**: builds the implementation from the dependencies it is given and
  returns it as the facade.
- **Composition root**: the place, usually `main`, that calls the factories and
  connects the blocks.
- **Shared kernel**: immutable data types that several blocks exchange, with
  small pure operations on them. It depends on nothing in the program.

Kinds of blocks:

- **Logic block**: makes decisions. It is deterministic and does no direct I/O;
  it may own in-memory state. It may use libraries that only compute on data.
- **Effect block**: touches the world (OS, files, network, database, clock,
  randomness, UI). It is thin and makes no business decisions.
- **Integration block**: runs a use case by passing data between logic and
  effect blocks. It decides nothing itself.
- **Subprogram**: holds a whole feature, decisions together with the effects
  only that feature needs. Outside it is one facade; inside it is a program in
  miniature that follows the same rules.

## Rules

### 1. Blocks talk only through public surfaces

Code outside a block uses only its public surface. Facades accept and return
immutable values, so state changes only through the facade of the block that
owns it.

### 2. Dependencies point down

Each block knows as little about other blocks as it can. Strata, top to bottom:

1. composition root
2. entry points (HTTP controllers, CLI commands, message consumers)
3. integration blocks
4. subprograms
5. logic blocks and effect blocks, side by side
6. shared kernel

A block depends only on lower strata. It may also build on a block of its own
kind, as long as there are no cycles. Logic blocks and effect blocks never
depend on each other.

### 3. Logic decides, others execute

This is IOSP at block level: logic blocks operate, integration blocks integrate.

- **Reads arrive as arguments.** The integration block reads first and passes
  the values in, including the current time and random values. When reads are
  expensive, read first what can already settle the decision, and the rest only
  if it is still needed.
- **Effects leave as data.** The logic returns what should happen, and the
  integration block hands it to an effect block.
- **Further reads are the exception.** When only the decision itself shows what
  to read next, the logic either returns the question as data and is called
  again with the answer, or declares a narrow interface that the composition
  root implements.

### 4. Dependencies arrive through the factory

A block never builds another top-level block. Only the composition root does,
and for inner blocks that role belongs to the factory of the block around them.

Framework magic stops at the block's edge: a block is plain code that works
without the application framework. In Spring, for example, a configuration class
receives the beans a block needs, calls its factory and registers the facade.

### 5. Tests run on fakes

Test a block through its facade and replace the effects around it with small
in-memory fakes. A fake lives next to the effect block it replaces, and a
subprogram lets its own tests supply fakes for its inner effects. Run the same
tests against a fake and the real effect block, so that the fake keeps behaving
like the original.

### 6. The build enforces the structure

A violation of rules 1-3 fails the build. Use the compiler's visibility rules
where they are enough and an architecture test, such as ArchUnit on the JVM,
where they are not. Take a ready tool for the stack and write only the checks it
lacks. Add the check together with the first block. It also covers what logic
blocks and the shared kernel use from outside the program, such as files, the
clock or randomness.

In an existing program, start the check with a list of the known violations.
The list may only shrink: new code follows the rules, and old code joins block
by block, without changing what the program does. Check that by running the old
and the new version on the same inputs, including requests that fail.

## Choosing blocks

The human owns the **block map**: a `BLOCKS.md` file listing every top-level
block with its kind and its responsibility in one sentence. The agent owns what
happens inside the blocks. Put every change to the map at the top of the pull request
description with the reason, so the human can judge it without reading the
implementation.

Start with few blocks and let the code show where the cuts are. A large block
that does one thing is fine; size alone is no reason to split.

- **Split** where a clean cut already exists: each part has a responsibility you
  can state in one sentence without "and", little data crosses the cut, and each
  part can be tested without the other. Otherwise keep the block whole.
- **Merge** blocks that keep changing together, or a block whose facade is
  nearly as complex as its implementation.
- **Nest** when a block does one job but its inside has become hard to follow:
  divide its `internal` into inner blocks and leave the facade as it was. Prefer
  this to adding top-level blocks. A logic block contains only logic blocks, an
  effect block only effect blocks, a subprogram any kind. An integration block
  may contain logic blocks for decisions that only it needs. The inside may have
  its own shared kernel, built on the outer one. Outside the block around it, an
  inner block may use only what both its own kind and that block may use.
- **Use a subprogram** when logic and effects serve a single feature and the
  program has several. An effect block shared by several features stays at the
  top level.

## Example

A program that sends reminders about overdue invoices:

```text
block map
  reminders     logic         decides which reminders to send
  invoices      effect        stores invoices
  mail          effect        sends e-mails
  reminder-run  integration   runs one round of reminders

reminder-run
  run(today):
    mail.send(reminders.decide(today, invoices.unpaid()))

test "reminds only about overdue invoices"
  result = createReminders().decide(today, [overdueInvoice, currentInvoice])
  assert result == [SendEmail(to overdueInvoice.email)]
```
