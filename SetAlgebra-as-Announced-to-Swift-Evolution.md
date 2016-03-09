This is what Tony announced as our final decision, plus the preposition splitting that our guidelines specify


```swift
protocol SetAlgebra : Equatable, ArrayLiteralConvertible {
  func insertingContents(of other: Self) -> Self
  func intersection(other: Self) -> Self
  func invertingIntersection(other: Self) -> Self
  func removingContents(of other: Self) -> Self

  mutating func insertContents(of other: Self)
  mutating func intersect(other: Self)
  mutating func invertIntersection(other: Self)  
  mutating func removeContents(of other: Self)

  // --- names in question end here ---

  associatedtype Element
  
  init()
  
  func contains(member: Element) -> Bool

  mutating func insert(member: Element)
  mutating func remove(member: Element) -> Element?

  func isSubset(of other: Self) -> Bool
  func isDisjoint(with other: Self) -> Bool
  func isSuperset(of other: Self) -> Bool

  var isEmpty: Bool { get }
  
  init<S : Sequence where S.Iterator.Element == Element>(_ sequence: S)

  static func element(a: Element, subsumes b: Element) -> Bool
  static func element(a: Element, isDisjointWith b: Element) -> Bool
}
```