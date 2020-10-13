MAGIC is an implementation of the Clojure programming language that runs on the C# virtual machine (known as the Common Language Runtime or CLR). It aims to be an improvement on the official C# implementation, ClojureCLR. In principle libraries written for Clojure work on MAGIC as well. However, because of the deep integration Clojure has with its host there is almost always a need to port these libraries to MAGIC before using them. This guide hopes to demonstrate the workflow behind porting a library from the Clojure ecosystem to MAGIC.

## Terminology

MAGIC is a complicated project with many related projects and ideas. It is helpful to provide some definitions before diving in.

- [CLR](https://docs.microsoft.com/en-us/dotnet/framework/get-started/overview) — The Common Language Runtime. The Virtual Machine that runs C# code. Produced and maintained by Microsoft.
- [ClojureCLR](https://github.com/clojure/clojure-clr) — The official implementation of Clojure targeting the CLR, written in C#. Includes a compiler, data structures, and runtime functionality. Maintained by [David Miller](https://github.com/dmiller).
- [MAGIC](https://github.com/nasser/magic) — The Morgan And Grand Iron Clojure compiler. An implementation of a Clojure compiler written in Clojure targeting the C# runtime. Includes a small runtime written in C# and reuses the data structures and runtime functionality from ClojureCLR. Maintained by [Ramsey Nasser](https://github.com/nasser).
- [Nostrand](https://github.com/nasser/nostrand) — A command line tool and REPL for Clojure on the CLR. Originally designed for ClojureCLR but now patched to support MAGIC as well. Maintained by [Ramsey Nasser](https://github.com/nasser).

## Install Nostrand
These instructions are written for the [MAGIC/Nostrand integration preview](https://github.com/nasser/nostrand/releases/tag/preview-1). They will be updated as the MAGIC/Nostrand integration progresses. Follow the instructions on the [release page](https://github.com/nasser/nostrand/releases/tag/preview-1) to install the `nos` command before proceeding.


## Select Library

The biggest difference between magic and ClojureJVM is the difference between the CLR and the JVM. The effort required to port libraries that make extensive use of interoperation with the JVM is going to be dominated by converting between Java and C# APIS. An ideal library for porting is one that is entirely or at least almost entirely pure Clojure with little interop. The opposite of that is a Clojure library that acts as a thin wrapper for a Java library.

For this guide we will porting the hiccup library as it is mostly pure Clojure but makes use of interop in a few places. The port lives at [nasser/hiccup-magic](https://github.com/nasser/hiccup-magic) and the [diff of the port](https://github.com/nasser/hiccup-magic/commit/15b023522a8b65debd63b70a3290fca0558f7391?branch=15b023522a8b65debd63b70a3290fca0558f7391) will be useful to study. The rest of this guide will walk you through how to approach a porting project like this. This port is not complete or perfect, but is meant to serves as an example of the intended workflow.

Clone the repository of the library you are porting to your hard disk to begin making changes.

## Dependencies

There are a few different package management approaches to Clojure libraries, the most popular one being Leiningen and the most recent one being deps. Nostrand does not use either because Leiningen depends on Java libraries and deps was released after Nostrand was built. It is a goal to support deps in the future in Nostrand.

The first step in porting a library involves converting its dependency format into Nostrand's. To begin a port do the following: 

1. Create a `project.edn` file
2. Fill it with a hash map that has the following entries
    1. `:source-paths` — a vector of strings indicating which paths to use to search for namespaces. Nostrand only includes the current directory (the directory containing project.edn) and does not use SRC by default
    2. `:dependencies` — a vector of dependencies. Nostrand's dependency syntax matches Leiningen, so you can copy this information out of `project.clj` if it is present, but *do not include Clojure as a dependency*.

hiccup has no dependencies other than Clojure. The `project.edn` file for hiccup looks like this:

```clojure
{:source-paths ["src"]}
```

### Subdependencies

If the library you are porting has dependencies on other Clojure libraries, you will have to port the dependencies first. You can then refer to the ported libraries in your `project.edn` file in order to pull in the versions. 

## Start a REPL

At the command line start a REPL with

```bash
$ cd path/to/hiccup/clone
$ nos repl
```

Nostrand will read the `project.edn` file and establish the correct environment before beginning by installing any dependencies and adding them to the load path.

The basic workflow from this point forward is to try and require and use the library as normal, or run the test suite if one is provided, and address any errors you encounter in turn.

Code that needs to be compiled differently for the CLR needs to be annotated with reader conditionals. This may require you to change file extensions from CLJ to CLJC, although Nostrand and MAGIC always have reader conditional support enabled, regardless of the file extension.

The kind of errors you will encounter are generally in one of the following categories.

## Java Types

As stated, the biggest difference between MAGIC and mainline Clojure is the difference between the CLR and the JVM. Most Clojure libraries will make reference to Java types and APIs (i.e. methods, fields) in either type hints or via the dot notation. Unfortunately there is currently not an automated way to enumerate all of the places where this happens, and the person doing the port will have to find each instance and address them individually.

### Static Cases

MAGIC is different from other Clojure implementations in that it is somewhat more static in terms of its approach to types. If a type is used as a type hint, MAGIC will treat it as an annotation and issue static compiler warnings if the type could not be found. This makes porting somewhat easier. By simply attempting to `require` hiccup at the REPL a number of issues come up.

Some types have identical semantics but different names. Java's `IllegalArgumentException` is the same as C#'s `ArgumentException`, so the following change is made to `src/hiccup/compiler.clj`

```diff
(defn- normalize-element*
   [[tag & content] merge-attributes-fn]
   (when (not (or (keyword? tag) (symbol? tag) (string? tag)))
-    (throw (IllegalArgumentException. (str tag " is not a valid element name."))))
+    (throw (new #?(:clj IllegalArgumentException :cljr ArgumentException)
+                (str tag " is not a valid element name."))))
   (let [[_ tag id class] (re-matches re-tag (util/as-str tag))
         classes          (if class (str/replace class "." " "))
         map-attrs        (first content)]
```

In some cases the types may have the same names but different method casing. Java conventions begin method names with a lower case character, while C#'s conventions begin them with an upper case character. This unfortunately requires changes like the following in `src/hiccup/util.clj` (`toString` becomes `ToString` and `equals` becomes `Equals`):

```diff
-(deftype RawString [^String s]
-  Object
-  (^String toString [this] s)
-  (^boolean equals [this other]
-    (and (instance? RawString other)
-         (= s  (.toString other)))))
+#?(:clj
+   (deftype RawString [^String s]
+     Object
+     (^String toString [this] s)
+     (^boolean equals [this other]
+       (and (instance? RawString other)
+            (= s  (.toString other)))))
+   :cljr
+   (deftype RawString [^String s]
+     Object
+     (^String ToString [this] s)
+     (^boolean Equals [this other]
+       (and (instance? RawString other)
+            (= s  (.ToString other))))))
```

Note that the level of granularity of the reader conditionals is up to the person writing the port. It was have been just as valid use reader conditionals inside the expressions directly, as in the following:

```clojure
(deftype RawString [^String s]
  Object
  (^String #?(:clj toString :cljr ToString) [this] s)
  (^boolean #?(:clj equals :cljr Equals) [this other]
   (and (instance? RawString other)
        (= s  (. other #?(:clj toString :cljr ToString))))))
```

I chose not to do this as I felt it more cluttered than the first example, but this is subjective.

A common task will be dealing with `:import`s in `ns` forms.

```diff
(ns hiccup.util
   "Utility functions for Hiccup."
   (:require [clojure.string :as str])
-  (:import java.net.URI
-           java.net.URLEncoder))
+  #?(:clj
+     (:import java.net.URI
+              java.net.URLEncoder)
+     :cljr
+     (:import System.Uri
+              System.Web.HttpUtility)))
```

Take care to update any methods related to the imported types as they may be different. In this case Java's `URLEncoder/encode` becomes C#'s `HttpUtility/UrlEncode`.

```diff
(extend-protocol URLEncode
   String
-  (url-encode [s] (URLEncoder/encode s *encoding*))
+  #?(:clr (url-encode [s] (URLEncoder/encode s *encoding*))
+     :cljr (url-encode [s] (HttpUtility/UrlEncode s *encoding*)))
```

### Dynamic Cases

The more challenging case is when interoperation is used in a context without type annotations or where type annotations do not flow properly. In these cases, MAGIC cannot issue static errors. If unannotated code references Java methods, you will get an error at runtime if this code path is ever hit. The only way to catch these cases is to use the library and run its test suite, if one is provided.

In some cases the types may have the same names but different method casing. Java conventions begin method names with a lower case character, while C#'s conventions begin them with an upper case character. This unfortunately requires changes like the following in `src/hiccup/util.clj`:

```diff
(defn escape-html
   "Change special characters into HTML character entities."
   [text]
-  (.. ^String (as-str text)
-    (replace "&"  "&amp;")
-    (replace "<"  "&lt;")
-    (replace ">"  "&gt;")
-    (replace "\"" "&quot;")
-    (replace "'" (if (= *html-mode* :sgml) "&#39;" "&apos;"))))
+  #?(:clr
+     (.. ^String (as-str text)
+         (replace "&"  "&amp;")
+         (replace "<"  "&lt;")
+         (replace ">"  "&gt;")
+         (replace "\"" "&quot;")
+         (replace "'" (if (= *html-mode* :sgml) "&#39;" "&apos;")))
+     :cljr
+     (.. ^String (as-str text)
+         (Replace "&"  "&amp;")
+         (Replace "<"  "&lt;")
+         (Replace ">"  "&gt;")
+         (Replace "\"" "&quot;")
+         (Replace "'" (if (= *html-mode* :sgml) "&#39;" "&apos;")))))
```

Given the `^String` hint MAGIC should have treated this as a static case, but it did not, likely indicating a type flow bug in MAGIC.

## Challenges

### No Equivalent C# APIs

There is a lot of overlap between the APIs provided by the c sharp standard library and those provided by Java. In many cases the conversion is a question of changing the casing of some identifiers or rewording them trivially. In more difficult cases there may not be a one-to-one correspondence between a type on the JVM and a type on the CLR. In this case it is the responsibility of the porter to design an equivalent solution.

The example above substitutes Java's `java.net.URI` for C#'s `System.Uri`. While this allows everything to compile, it is not a perfect substitution. Calling `(Uri. "/")` as the test suite does is correct from an API perspective (the `Uri` type has a constructor that takes a string) but throws a `System.UriFormatException: Invalid URI: The format of the URI could not be determined.` exception if evaluated because the C# type has different requirements than the Java type. Bridging these differences is the job of the port author.

Another kind of difference is in how numbers are treated. Java has a general `Number` type, but C# does not. In this example of a port I chose to simply skip the functionality. A better solution would involve a separate test case for every C# number type. The change is in `src/hiccup/compiler.clj`:

```diff
(defn- compile-seq
 "Compile a sequence of data-structures into HTML."
 [content]
 (doall (for [expr content]
         (cond
             (vector? expr) (compile-element expr)
             (string? expr) (escape-html expr)
             (keyword? expr) (escape-html (name expr))
             (util/raw-string? expr) expr
             (literal? expr) (escape-html expr)
             (hint? expr String) `(escape-html ~expr)
-            (hint? expr Number) expr
+            #?@(:clj [(hint? expr Number) expr])
             (seq? expr) (compile-form expr)
             :else `(render-html ~expr)))))
```

### MAGIC Bugs and Limitations

Finally, MAGIC itself is fairly new and a subject to its own limitations and bugs.

- `pprint` is known to be buggy and should be avoided if possible for now.
- There are various minor bugs stemming from the fact that MAGIC has not been used extensively in production yet.
- Error reporting is quite noisy and not very good. This is a high priority issue.