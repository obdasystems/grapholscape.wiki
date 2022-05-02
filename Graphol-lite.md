# GRAPHOL-*lite*

A simplified version of Graphol.

## Forbidden Axioms and Expressions
| Expression                             | Example                                                            |
| -------------------------------------- | :----:                                                             |
| Data types                             | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/datatype.JPG" width="20%">                 |
| Universal restrictions                 | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/forall.JPG" width="15%">                   | 
| Qualified existentials                 | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/qualified-exist.JPG" width="50%">          | 
| Role chains                            | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/role-chain.JPG" width="50%">               | 
| Negations                              | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/not.JPG" width="15%">                      | 
| Complex Expressions¹                   | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/complex-hierarchies.JPG" width="50%">      |
| Enumerations                           | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/oneof.JPG" width="50%">                    | 
| Intersections with outgoing inclusions | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/and-outgoing-isa.JPG" width="50%">         |
| Unions with incoming inclusions        | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/or-incoming-isa.JPG" width="50%">          |
| Inclusions between existentials        | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/isa-between-existentials.JPG" width="40%"> |
| Existentials as input of something     | <img src="https://github.com/obdasystems/grapholscape/wiki/img/forbidden/existentials-as-input.JPG" width="50%">    |

¹ : constructor nodes as input of other constructor nodes are not allowed 

## Edges
| Edge                                     | name                | Description   |               
| :--------------------------------------: | :-----------------: | ------------- |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/edges/basic-edge.JPG" width="">      | Basic            | Basic concept of relation between two elements. Input edges in hierarchies are now basic edges. Aattributes now are connected with basic edges |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/edges/domain-edge.JPG" width="">     | Role Domain      | Denotes that the element connected participate in the domain of the role (the square connector is always placed toward the role)|
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/edges/range-edge.JPG" width="">      | Role Range       | Denotes that the element connected participate in the range of the role (the square connector is always placed toward the role) |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/edges/union-edge.JPG" width="">      | Union\*          | The union of the source nodes is in **is-a** relation with the target concept  |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/edges/disj-union-edge.JPG" width=""> | Disjoint Union\* | The disjoint union of the source nodes is in **is-a** relation with the target concept |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/edges/inclusion.JPG" width="">       | Inclusion        | The source node is in **is-a** relation with the target node |

\* A `C` label will be added in case of complete unions (either disjoint or not disjoint)

## Transformations
Some common expressions have a direct translation from GRAPHOL to GRAPHOL-*lite* recalling notations used in other modelling languages such as UML or ER models.

| Graphol                                      | Graphol-*lite*                                    | Description                                   |
| :------------------------------------------: | :------------------------------------------------:| --------------------------------------------- |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/or.JPG" width="90%">               | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/or-lite.JPG" width="85%">               | Union                                         |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/or-complete.JPG" width="90%">      | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/or-complete-lite.JPG" width="85%">      | Complete Union                                |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/disj-or.JPG" width="90%">          | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/disj-or-lite.JPG" width="85%">          | Disjoint Union                                |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/disj-or-complete.JPG" width="90%"> | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/disj-or-complete-lite.JPG" width="85%"> | Disjoint Complete Union                       |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/and.JPG" width="90%">              | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/and-lite.JPG" width="85%">              | Intersection:  splitted in **is-a** relations |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/role-domain.JPG" width="95%">      | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/role-domain-lite.JPG" width="90%">      | Role Domain                                   |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/role-range.JPG" width="95%">       | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/role-range-lite.JPG" width="90%">       | Role Range                                    |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/inverse-of.JPG" width="95%">       | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/inverse-of-lite.JPG" width="90%">       | Role Inverse                                  |
| <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/typizations.JPG" width="95%">      | <img src="https://github.com/obdasystems/grapholscape/wiki/img/transformations/typizations-lite.JPG" width="85%">      | Role (range or domain) typizations on unions or intersections  |