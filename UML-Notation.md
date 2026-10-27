Use this notation for all team UML class diagrams. It follows **01_OO-2026.pdf, Objects, UML, and Kotlin** and the plain appearance of the Assignment 1 RapidRecall diagram. The lecture determines which symbols are allowed; the assignment diagram supplies a layout reference, not additional notation. Examples below are small teaching models, not changes to the Campsbridge schema.

## Shared drawing style

- White class boxes, black outlines and connectors, Arial 14 pt, bold centred class names, left-aligned members. Use the same font and line weight throughout. Colour carries no UML meaning.
- Stack compartments as **name / attributes / operations**. Omit member details only when they are not needed; use name-only boxes for references to a class defined elsewhere.
- Use short relationship labels, place multiplicities beside the relevant ends, and keep labels clear of arrows and diamonds. Put superclasses and interfaces above their implementations. Prefer straight connectors; use right-angle routing when it prevents crossings.
- Use `+`, `-`, and `#` only for the access levels below. Keep Kotlin type names such as `Int`, `String`, `Unit`, `Account?` and `List<Reservation>` in signatures. These type spellings are code descriptions, not extra UML symbols. Explain Kotlin `internal`, private setters, abstract/sealed classes, enum values and derived values in adjacent prose when needed.
- Draw a relationship because it describes retained references or whole/part ownership, not simply because a type appears in a method parameter. Never turn a composable function into a class to fit the diagram.
- Use exactly the relationship forms below. Do not carry over the Assignment 1 dashed **Uses** arrows or its enum boxes. This lecture does not teach their notation. Do not add custom `«sealed interface»`, `«data»`, or `«abstract»` stereotypes, static underlines, abstract italics, dependency arrows, package symbols, sequence/state/use-case notation or other symbols merely mentioned elsewhere. Abstract classes are discussed in Kotlin, but no distinct UML abstract-class styling is demonstrated here. Describe those facts in prose rather than inventing a symbol.

## Reading multiplicity

| Mark near an end | Number of objects at that end for one object at the other end |
| --- | --- |
| `1` | Exactly one. |
| `0..*` | Zero or more. |
| `1..*` | One or more. |

These are the multiplicity forms shown in the lecture. Navigability says which references can be followed; multiplicity says how many objects are related; a diamond says who owns or groups the parts. They answer different questions. If a needed cardinality is outside these examples, explain it in accompanying prose until the team agrees on a lecture-supported extension.

## Using the editable examples

[Download all examples as one draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/examples.drawio). It contains one named page per example.

Each folded block below is an **uncompressed `mxGraphModel`**. In diagrams.net/draw.io, open a blank diagram, choose **Extras → Edit Diagram**, replace the XML with the copied block, and apply it. Work in a blank document so replacing XML does not discard an existing diagram. Copy the resulting shapes into your working diagram and change names, members and multiplicities. The boxes and connectors remain editable and connected when moved. Importing the downloadable file is an alternative.

## Notation examples

### 01. Class box

Use a rectangle for a class. A name-only box is enough when referring to a class defined elsewhere; the expanded form has name, attributes and operations compartments. Empty compartments are allowed.

**Example:** Both boxes name the same kind of class; they are alternative levels of detail, not two classes to connect.

![Class box](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/01-class.png)

Lecture reference: PDF page 21 / printed slide 21.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="01-class-class" value="Campsite" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="80" y="60" width="220" height="32" />
    </mxCell>
    <mxCell id="01-class-detail" value="Campsite" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="380" y="60" width="220" height="92" />
    </mxCell>
    <mxCell id="01-class-detail-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="01-class-detail">
      <mxGeometry as="geometry" y="32" width="220" height="30" />
    </mxCell>
    <mxCell id="01-class-detail-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="01-class-detail">
      <mxGeometry as="geometry" y="62" width="220" height="30" />
    </mxCell>
    <mxCell id="01-class-detail-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="01-class-detail">
      <mxGeometry as="geometry" y="62" width="220" height="1" />
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 02. Attributes, operations and visibility

Use `name: Type` for an attribute and `name(parameter: Type): ReturnType` for an operation. A constructor has the class name and no return type. Prefix members with `+` public, `-` private or `#` protected. These symbols describe access; they do not describe whether a value is mutable.

**Example:** Frame has two private coordinates, a public constructor and move operation, and a protected drawing operation. This is an illustrative signature set.

![Attributes, operations and visibility](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/02-members.png)

Lecture reference: PDF pages 24–25 / printed slides 24–25.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="02-members-frame" value="Frame" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="60" y="50" width="500" height="156" />
    </mxCell>
    <mxCell id="02-members-frame-attributes" value="- x: Int&lt;br&gt;- y: Int" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="02-members-frame">
      <mxGeometry as="geometry" y="32" width="500" height="52" />
    </mxCell>
    <mxCell id="02-members-frame-operations" value="+ Frame(name: String, x: Int, y: Int)&lt;br&gt;+ moveTo(x: Int, y: Int): Unit&lt;br&gt;# drawText(text: String): Unit" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="02-members-frame">
      <mxGeometry as="geometry" y="84" width="500" height="72" />
    </mxCell>
    <mxCell id="02-members-frame-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="02-members-frame">
      <mxGeometry as="geometry" y="84" width="500" height="1" />
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 03. Association and multiplicity

Use a solid line for a relationship without claiming whole/part ownership. Put the relationship name near the line and multiplicity near each end. A number at the Wine end counts Wine objects for one Food object, and vice versa. A plain line leaves navigability unspecified; the lecture says it usually implies two-way references.

**Example:** One Food may go with zero or more Wines; one Wine may go with zero or more Foods. No lifetime ownership is asserted.

![Association and multiplicity](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/03-association.png)

Lecture reference: PDF pages 26–27, 35 / printed slides 26–27, 35.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="03-association-food" value="Food" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="50" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="03-association-food-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="03-association-food">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="03-association-food-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="03-association-food">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="03-association-food-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="03-association-food">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="03-association-wine" value="Wine" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="460" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="03-association-wine-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="03-association-wine">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="03-association-wine-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="03-association-wine">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="03-association-wine-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="03-association-wine">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="03-association-edge1" value="goes well with" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=none;endArrow=none;exitX=1;exitY=0.5;entryX=0;entryY=0.5;" edge="1" parent="1" source="03-association-food" target="03-association-wine">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
    <mxCell id="03-association-edge1-source" value="0..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="03-association-edge1">
      <mxGeometry as="geometry" x="-1" relative="1">
        <mxPoint as="offset" x="30" y="-18" />
      </mxGeometry>
    </mxCell>
    <mxCell id="03-association-edge1-target" value="0..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="03-association-edge1">
      <mxGeometry as="geometry" x="1" relative="1">
        <mxPoint as="offset" x="-30" y="-18" />
      </mxGeometry>
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 04. One-way navigability

Use a solid line with an open arrowhead pointing toward the class whose objects can be reached by following references. The arrow describes reference direction, not control flow, time or inheritance. Multiplicity remains independent of direction.

**Example:** Each ClassA holds references to one or more ClassB objects. Each ClassB is related to one ClassA, but does not hold a reverse reference.

![One-way navigability](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/04-navigability.png)

Lecture reference: PDF page 35 / printed slide 35; summary PDF page 89 / printed slide 93.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="04-navigability-a" value="ClassA" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="50" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="04-navigability-a-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="04-navigability-a">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="04-navigability-a-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="04-navigability-a">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="04-navigability-a-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="04-navigability-a">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="04-navigability-b" value="ClassB" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="460" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="04-navigability-b-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="04-navigability-b">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="04-navigability-b-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="04-navigability-b">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="04-navigability-b-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="04-navigability-b">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="04-navigability-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=none;endArrow=open;endFill=0;exitX=1;exitY=0.5;entryX=0;entryY=0.5;" edge="1" parent="1" source="04-navigability-a" target="04-navigability-b">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
    <mxCell id="04-navigability-edge1-source" value="1" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="04-navigability-edge1">
      <mxGeometry as="geometry" x="-1" relative="1">
        <mxPoint as="offset" x="30" y="-18" />
      </mxGeometry>
    </mxCell>
    <mxCell id="04-navigability-edge1-target" value="1..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="04-navigability-edge1">
      <mxGeometry as="geometry" x="1" relative="1">
        <mxPoint as="offset" x="-30" y="-18" />
      </mxGeometry>
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 05. Explicit two-way navigability

Use open arrowheads at both ends when both classes actually retain references to the other and making that explicit helps the reader. The lecture calls this form rare; do not add reverse references just to draw a symmetric diagram.

**Example:** A can navigate to one or more Bs, and B can navigate to one or more As.

![Explicit two-way navigability](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/05-two-way.png)

Lecture reference: PDF page 36 / printed slide 36.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="05-two-way-a" value="ClassA" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="50" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="05-two-way-a-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="05-two-way-a">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="05-two-way-a-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="05-two-way-a">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="05-two-way-a-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="05-two-way-a">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="05-two-way-b" value="ClassB" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="460" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="05-two-way-b-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="05-two-way-b">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="05-two-way-b-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="05-two-way-b">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="05-two-way-b-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="05-two-way-b">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="05-two-way-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=open;startFill=0;endArrow=open;endFill=0;exitX=1;exitY=0.5;entryX=0;entryY=0.5;" edge="1" parent="1" source="05-two-way-a" target="05-two-way-b">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
    <mxCell id="05-two-way-edge1-source" value="1..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="05-two-way-edge1">
      <mxGeometry as="geometry" x="-1" relative="1">
        <mxPoint as="offset" x="30" y="-18" />
      </mxGeometry>
    </mxCell>
    <mxCell id="05-two-way-edge1-target" value="1..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="05-two-way-edge1">
      <mxGeometry as="geometry" x="1" relative="1">
        <mxPoint as="offset" x="-30" y="-18" />
      </mxGeometry>
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 06. Aggregation with a variable number of parts

Use a hollow diamond at the whole end for a weak whole/part relationship. Parts can be shared and can exist independently of the whole. A collection alone is not evidence of composition.

**Example:** A Section groups zero or more Students; the same Student may belong to several Sections. Removing a Section does not destroy its Students.

![Aggregation with a variable number of parts](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/06-aggregation.png)

Lecture reference: PDF pages 28–29, 33 / printed slides 28–29, 33.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="06-aggregation-section" value="Section" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="50" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="06-aggregation-section-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="06-aggregation-section">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="06-aggregation-section-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="06-aggregation-section">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="06-aggregation-section-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="06-aggregation-section">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="06-aggregation-student" value="Student" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="460" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="06-aggregation-student-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="06-aggregation-student">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="06-aggregation-student-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="06-aggregation-student">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="06-aggregation-student-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="06-aggregation-student">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="06-aggregation-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=diamond;startFill=0;endArrow=none;exitX=1;exitY=0.5;entryX=0;entryY=0.5;" edge="1" parent="1" source="06-aggregation-section" target="06-aggregation-student">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
    <mxCell id="06-aggregation-edge1-source" value="0..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="06-aggregation-edge1">
      <mxGeometry as="geometry" x="-1" relative="1">
        <mxPoint as="offset" x="30" y="-18" />
      </mxGeometry>
    </mxCell>
    <mxCell id="06-aggregation-edge1-target" value="0..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="06-aggregation-edge1">
      <mxGeometry as="geometry" x="1" relative="1">
        <mxPoint as="offset" x="-30" y="-18" />
      </mxGeometry>
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 07. Aggregation with a fixed number of parts

The same hollow diamond also works for a fixed number of shared parts. Choose multiplicities from the model rather than assuming that aggregation means a list.

**Example:** Every Frame has one shared default Size. A Size may be reused by zero or more Frames. The diamond stays beside Frame.

![Aggregation with a fixed number of parts](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/07-fixed-aggregation.png)

Lecture reference: PDF page 30 / printed slide 30.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="07-fixed-aggregation-frame" value="Frame" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="50" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-frame-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="07-fixed-aggregation-frame">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-frame-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="07-fixed-aggregation-frame">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-frame-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="07-fixed-aggregation-frame">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-size" value="Size" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="460" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-size-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="07-fixed-aggregation-size">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-size-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="07-fixed-aggregation-size">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-size-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="07-fixed-aggregation-size">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=diamond;startFill=0;endArrow=none;exitX=1;exitY=0.5;entryX=0;entryY=0.5;" edge="1" parent="1" source="07-fixed-aggregation-frame" target="07-fixed-aggregation-size">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
    <mxCell id="07-fixed-aggregation-edge1-source" value="0..*" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="07-fixed-aggregation-edge1">
      <mxGeometry as="geometry" x="-1" relative="1">
        <mxPoint as="offset" x="30" y="-18" />
      </mxGeometry>
    </mxCell>
    <mxCell id="07-fixed-aggregation-edge1-target" value="1" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="07-fixed-aggregation-edge1">
      <mxGeometry as="geometry" x="1" relative="1">
        <mxPoint as="offset" x="-30" y="-18" />
      </mxGeometry>
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 08. Composition

Use a filled diamond at the whole end for exclusive parts whose lifecycle belongs to that whole. The same part object cannot belong to two wholes; destroying the whole destroys its owned parts in the model. This is a lifecycle claim, not a foreign-key or database-delete instruction.

**Example:** Each Circle owns one Point representing its centre. That Point belongs exclusively to that Circle. Other Circles can own different Point objects.

![Composition](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/08-composition.png)

Lecture reference: PDF pages 31–33 / printed slides 31–33.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="08-composition-circle" value="Circle" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="50" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="08-composition-circle-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="08-composition-circle">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="08-composition-circle-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="08-composition-circle">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="08-composition-circle-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="08-composition-circle">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="08-composition-point" value="Point" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="460" y="70" width="170" height="92" />
    </mxCell>
    <mxCell id="08-composition-point-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="08-composition-point">
      <mxGeometry as="geometry" y="32" width="170" height="30" />
    </mxCell>
    <mxCell id="08-composition-point-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="08-composition-point">
      <mxGeometry as="geometry" y="62" width="170" height="30" />
    </mxCell>
    <mxCell id="08-composition-point-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="08-composition-point">
      <mxGeometry as="geometry" y="62" width="170" height="1" />
    </mxCell>
    <mxCell id="08-composition-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=diamond;startFill=1;endArrow=none;exitX=1;exitY=0.5;entryX=0;entryY=0.5;" edge="1" parent="1" source="08-composition-circle" target="08-composition-point">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
    <mxCell id="08-composition-edge1-source" value="1" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="08-composition-edge1">
      <mxGeometry as="geometry" x="-1" relative="1">
        <mxPoint as="offset" x="30" y="-18" />
      </mxGeometry>
    </mxCell>
    <mxCell id="08-composition-edge1-target" value="1" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];fontFamily=Arial;fontSize=14;fontColor=#000000;labelBackgroundColor=#ffffff;" vertex="1" connectable="0" parent="08-composition-edge1">
      <mxGeometry as="geometry" x="1" relative="1">
        <mxPoint as="offset" x="-30" y="-18" />
      </mxGeometry>
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 09. Implementation inheritance

Use a solid line and hollow triangular arrowhead pointing from subclass to superclass. Use it for an actual “is-a” inheritance relationship, with substitutable behaviour, not for an object that merely contains another object. Do not add multiplicities to inheritance.

**Example:** Circle extends Shape. Place Shape above Circle. An interface extending another interface uses this same generalization line, with both boxes identified as interfaces.

![Implementation inheritance](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/09-inheritance.png)

Lecture reference: PDF page 45 / printed slide 47; interface inheritance discussed on PDF page 59 / printed slide 61.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="09-inheritance-base" value="Shape" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="140" y="40" width="220" height="92" />
    </mxCell>
    <mxCell id="09-inheritance-base-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="09-inheritance-base">
      <mxGeometry as="geometry" y="32" width="220" height="30" />
    </mxCell>
    <mxCell id="09-inheritance-base-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="09-inheritance-base">
      <mxGeometry as="geometry" y="62" width="220" height="30" />
    </mxCell>
    <mxCell id="09-inheritance-base-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="09-inheritance-base">
      <mxGeometry as="geometry" y="62" width="220" height="1" />
    </mxCell>
    <mxCell id="09-inheritance-sub" value="Circle" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="140" y="240" width="220" height="92" />
    </mxCell>
    <mxCell id="09-inheritance-sub-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="09-inheritance-sub">
      <mxGeometry as="geometry" y="32" width="220" height="30" />
    </mxCell>
    <mxCell id="09-inheritance-sub-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="09-inheritance-sub">
      <mxGeometry as="geometry" y="62" width="220" height="30" />
    </mxCell>
    <mxCell id="09-inheritance-sub-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="09-inheritance-sub">
      <mxGeometry as="geometry" y="62" width="220" height="1" />
    </mxCell>
    <mxCell id="09-inheritance-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=none;endArrow=block;endFill=0;exitX=0.5;exitY=0;entryX=0.5;entryY=1;" edge="1" parent="1" source="09-inheritance-sub" target="09-inheritance-base">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 10. Boxed interface and implementation

Use a class-shaped box with `«interface»` above its name to list an interface contract. Implementation uses a dashed line and hollow triangular arrowhead pointing toward the interface. This is the dashed relationship taught here; it is not a generic “Uses” dependency.

**Example:** Color implements Cloneable and provides clone(). Use the boxed form by default in team diagrams so the contract is visible.

![Boxed interface and implementation](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/10-interface.png)

Lecture reference: PDF page 61 / printed slide 63; summary PDF page 89 / printed slide 93.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="10-interface-contract" value="«interface»&lt;br&gt;Cloneable" style="swimlane;html=1;startSize=52;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="90" y="40" width="290" height="114" />
    </mxCell>
    <mxCell id="10-interface-contract-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="10-interface-contract">
      <mxGeometry as="geometry" y="52" width="290" height="30" />
    </mxCell>
    <mxCell id="10-interface-contract-operations" value="+ clone(): Cloneable" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="10-interface-contract">
      <mxGeometry as="geometry" y="82" width="290" height="32" />
    </mxCell>
    <mxCell id="10-interface-contract-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="10-interface-contract">
      <mxGeometry as="geometry" y="82" width="290" height="1" />
    </mxCell>
    <mxCell id="10-interface-impl" value="Color" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="90" y="280" width="290" height="94" />
    </mxCell>
    <mxCell id="10-interface-impl-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="10-interface-impl">
      <mxGeometry as="geometry" y="32" width="290" height="30" />
    </mxCell>
    <mxCell id="10-interface-impl-operations" value="+ clone(): Cloneable" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="10-interface-impl">
      <mxGeometry as="geometry" y="62" width="290" height="32" />
    </mxCell>
    <mxCell id="10-interface-impl-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="10-interface-impl">
      <mxGeometry as="geometry" y="62" width="290" height="1" />
    </mxCell>
    <mxCell id="10-interface-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=none;endArrow=block;endFill=0;dashed=1;dashPattern=6 4;exitX=0.5;exitY=0;entryX=0.5;entryY=1;" edge="1" parent="1" source="10-interface-impl" target="10-interface-contract">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

### 11. Compact interface notation

The lecture also shows the interface as a named small circle joined to the implementing class by a solid stem. Use this compact alternative only when the interface operations are already documented; our default remains the boxed form. Do not add an arrowhead or fill the circle.

**Example:** Color provides the Cloneable interface. This is an alternative to the boxed interface and realization example, not a second relationship to add beside it.

![Compact interface notation](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/uml-notation/11-lollipop.png)

Lecture reference: PDF page 61 / printed slide 63.

<details>
<summary>Copy draw.io XML</summary>

```xml
<mxGraphModel grid="1" gridSize="10" guides="1" connect="1" arrows="1" page="0" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="11-lollipop-impl" value="Color" style="swimlane;html=1;startSize=32;horizontal=1;collapsible=0;rounded=0;fillColor=#ffffff;swimlaneFillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;fontStyle=1;align=center;verticalAlign=top;spacingTop=6;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="100" y="180" width="220" height="92" />
    </mxCell>
    <mxCell id="11-lollipop-impl-attributes" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="11-lollipop-impl">
      <mxGeometry as="geometry" y="32" width="220" height="30" />
    </mxCell>
    <mxCell id="11-lollipop-impl-operations" value="" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#000000;fontFamily=Arial;fontSize=14;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;whiteSpace=wrap;overflow=hidden;connectable=0;" vertex="1" parent="11-lollipop-impl">
      <mxGeometry as="geometry" y="62" width="220" height="30" />
    </mxCell>
    <mxCell id="11-lollipop-impl-divider" value="" style="shape=line;strokeColor=#000000;strokeWidth=1;fillColor=none;html=1;connectable=0;" vertex="1" parent="11-lollipop-impl">
      <mxGeometry as="geometry" y="62" width="220" height="1" />
    </mxCell>
    <mxCell id="11-lollipop-interface" value="Cloneable" style="ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#ffffff;strokeColor=#000000;strokeWidth=1;fontFamily=Arial;fontSize=14;fontColor=#000000;labelPosition=center;verticalLabelPosition=top;align=center;verticalAlign=bottom;spacingBottom=8;" vertex="1" parent="1">
      <mxGeometry as="geometry" x="190" y="60" width="40" height="40" />
    </mxCell>
    <mxCell id="11-lollipop-edge1" value="" style="edgeStyle=none;rounded=0;html=1;strokeColor=#000000;strokeWidth=1;fontColor=#000000;fontFamily=Arial;fontSize=14;labelBackgroundColor=#ffffff;verticalAlign=bottom;spacingBottom=6;startSize=14;endSize=14;startArrow=none;endArrow=none;exitX=0.5;exitY=0;entryX=0.5;entryY=1;" edge="1" parent="1" source="11-lollipop-impl" target="11-lollipop-interface">
      <mxGeometry as="geometry" relative="1" />
    </mxCell>
  </root>
</mxGraphModel>
```

</details>

## Before sharing a diagram

Check that each triangle points to the superclass/interface, each diamond sits beside the whole, and each open arrow matches actual reference direction. Read multiplicities aloud in both directions. Check that composition really implies exclusive parts and linked lifetimes. Keep detailed class definitions in one owning diagram and use name-only references elsewhere. Save the editable `.drawio` source alongside a readable export and a short explanation of responsibilities.

[UML packages](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Packages) owns diagram scope, package assignments and delivery. This page owns notation and reusable drawing examples. Page numbers above count PDF pages; printed slide numbers differ later in the lecture.
