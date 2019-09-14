# GRAPHOL-*lite*

A simplified version of Graphol.

## Forbidden Axioms and Expressions
| Expression                             | Example                                                            |
| -------------------------------------- | :----:                                                             |
| Data types                             | <img src="img/forbidden/datatype.jpg" width="20%">                 |
| Universal restrictions                 | <img src="img/forbidden/forall.jpg" width="15%">                   | 
| Qualified existentials                 | <img src="img/forbidden/qualified-exist.jpg" width="50%">          | 
| Role chains                            | <img src="img/forbidden/role-chain.jpg" width="50%">               | 
| Negations                              | <img src="img/forbidden/not.jpg" width="15%">                      | 
| Complex Expressions¹                   | <img src="img/forbidden/complex-hierarchies.jpg" width="50%">      |
| Enumerations                           | <img src="img/forbidden/oneof.jpg" width="50%">                    | 
| Intersections with outgoing inclusions | <img src="img/forbidden/and-outgoing-isa.jpg" width="50%">         |
| Unions with incoming inclusions        | <img src="img/forbidden/or-incoming-isa.jpg" width="50%">          |
| Inclusions between existentials        | <img src="img/forbidden/isa-between-existentials.jpg" width="40%"> |
| Existentials as input of something     | <img src="img/forbidden/existentials-as-input.jpg" width="50%">    |

¹ : constructor nodes as input of other constructor nodes are not allowed 

## Edges
| Edge                                     | name                | Description   |               
| :--------------------------------------: | :-----------------: | ------------- |
| <img src="img/edges/basic-edge.jpg" width="">      | Basic            | Basic concept of relation between two elements. Input edges in hierarchies are now basic edges. Aattributes now are connected with basic edges |
| <img src="img/edges/domain-edge.jpg" width="">     | Role Domain      | Denotes that the element connected participate in the domain of the role (the square connector is always placed toward the role)|
| <img src="img/edges/range-edge.jpg" width="">      | Role Range       | Denotes that the element connected participate in the range of the role (the square connector is always placed toward the role) |
| <img src="img/edges/union-edge.jpg" width="">      | Union\*          | The union of the source nodes is in **is-a** relation with the target concept  |
| <img src="img/edges/disj-union-edge.jpg" width=""> | Disjoint Union\* | The disjoint union of the source nodes is in **is-a** relation with the target concept |
| <img src="img/edges/inclusion.jpg" width="">       | Inclusion        | The source node is in **is-a** relation with the target node |

\* A `C` label will be added in case of complete unions (either disjoint or not disjoint)

## Transformations
Some common expressions have a direct translation from GRAPHOL to GRAPHOL-*lite* recalling notations used in other modelling languages such as UML or ER models.

| Graphol                                      | Graphol-*lite*                                    | Description                                   |
| :------------------------------------------: | :------------------------------------------------:| --------------------------------------------- |
| <img src="img/transformations/or.jpg" width="90%">               | <img src="img/transformations/or-lite.jpg" width="85%">               | Union                                         |
| <img src="img/transformations/or-complete.jpg" width="90%">      | <img src="img/transformations/or-complete-lite.jpg" width="85%">      | Complete Union                                |
| <img src="img/transformations/disj-or.jpg" width="90%">          | <img src="img/transformations/disj-or-lite.jpg" width="85%">          | Disjoint Union                                |
| <img src="img/transformations/disj-or-complete.jpg" width="90%"> | <img src="img/transformations/disj-or-complete-lite.jpg" width="85%"> | Disjoint Complete Union                       |
| <img src="img/transformations/and.jpg" width="90%">              | <img src="img/transformations/and-lite.jpg" width="85%">              | Intersection:  splitted in **is-a** relations |
| <img src="img/transformations/role-domain.jpg" width="95%">      | <img src="img/transformations/role-domain-lite.jpg" width="90%">      | Role Domain                                   |
| <img src="img/transformations/role-range.jpg" width="95%">       | <img src="img/transformations/role-range-lite.jpg" width="90%">       | Role Range                                    |
| <img src="img/transformations/inverse-of.jpg" width="95%">       | <img src="img/transformations/inverse-of-lite.jpg" width="90%">       | Role Inverse                                  |
| <img src="img/transformations/typizations.jpg" width="95%">      | <img src="img/transformations/typizations-lite.jpg" width="85%">      | Role (range or domain) typizations on unions or intersections  |