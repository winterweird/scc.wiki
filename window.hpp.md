# window.hpp

This page describes the Window class defined in `window.hpp`.

## Table of contents:

- [class Window](#class-window)
  - [Description](#description)
  - [Constructors](#constructor)
  - [Fields](#fields)
  - [Methods](#methods)

## class Window

### Description

The Window class is a quick and simple way to create an SDL_Window. Usually the window is the first thing your application creates, as it allows you to draw things to the screen.

### Fields
#### Table of contents
- static const int DEFAULT_WIDTH
- static const int DEFAULT_HEIGHT
- static const int DEFAULT_INIT_FLAGS
- std::unique_ptr\<Renderer\> renderer
- std::unique_ptr\<GLContext\> context

#### DEFAULT_WIDTH : int

**Access:** public

**Modifiers:** `static const`

**Initial value:** 800

#### DEFAULT_HEIGHT : int

**Access:** public

**Modifiers:** `static const`

**Initial value:** 600

#### DEFAULT_INIT_FLAGS : int

**Access:** public

**Modifiers:** `static const`

**Initial value:** 0

#### renderer : unique_ptr\<Renderer\>

**Access:** public

**Modifiers:** none

**Initial value:** nullptr

#### context : unique_ptr\<GLContext\>

**Access:** public

**Modifiers:** none

**Initial value:** nullptr

### Methods

TODO
