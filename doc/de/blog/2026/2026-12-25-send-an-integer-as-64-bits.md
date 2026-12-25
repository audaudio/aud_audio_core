<!--
@license
Copyright (c) Audanika. All Rights Reserved.

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Eine Ganzzahl mit 64 Bit senden

## Motivation

- OSC hat zwei Ganzzahlen, `i` mit 32 Bit und `h` mit 64. Ein `int` in Dart sagt
  nichts über seine Breite, deshalb bekam jeder das Tag `i`.
- Ein Empfänger, der nur `h` nimmt, etwa für eine Stelle in einer langen Datei,
  war mit einer kleinen Zahl nicht zu erreichen.

## Strategie

- Den Sender die Breite mit einem eigenen Typ angeben lassen.
- Einen einfachen `int` lassen, wie er ist, damit sich keine Nachricht ändert,
  die heute gesendet wird.

## Das Argument

- `AudOscInt64(5)` ist ein Argument einer `AudOscMessage` mit dem Typ-Tag `h`,
  wie klein sein Wert auch ist.
- In JSON ist es ein Objekt mit dem Schlüssel `h`, wie die anderen Argumente mit
  Tag.
- Zwei Nachrichten sind nur gleich, wenn auch die Breite ihrer Ganzzahlen gleich
  ist.

## Nachweis

- Tests des Tag-Strings einer Nachricht mit beiden Arten, von JSON hin und
  zurück und der Gleichheit. Kein vorhandener Test hat sich geändert.

## Offene Punkte

- Ein `h`, das ankommt, wird ein einfacher `int`: Ein Empfänger in Dart erfährt
  die Breite nicht.
