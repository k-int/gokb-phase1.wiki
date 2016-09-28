# Fundamental

## Parts Explosion

The gokb datamodel is based upon the parts explosion pattern, and in it's simplest form can be represented as follows:

[[https://github.com/k-int/gokb-phase1/blob/ebooks_pilot/images/GOKb%20Datamodel%201.png]]

The fundamental unit in the PE model is the component (KBComponent) and the fundamental connectivity is provided by the Combo. A component may be recursively "Exploded" by navigating any of its 1:M combo properties.

## Extended Entity - Relational / Object Relational Concepts

GOKb exploits the fundamental underlying Hibernate ORM by subclassing components as needed for specific application types, for example, a component can represent any of a TitleInstance, a Package, a Platform, a TIPP (See later), an Organisation - or many other fundamental system concepts. Class herarchies are generally not used in the data model outside the KBComponent structure, there are some exceptions tho - just watch for the extends <<Superclass>> marker on objects in the domain directory.

## When does GOKb use a Component vs a normal Object/Table

## Whats a TIPP

## Examples

