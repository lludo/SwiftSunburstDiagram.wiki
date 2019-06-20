```swift
/// The SunburstConfiguration is the main configuration class used to create the SunburstView
public class SunburstConfiguration: BindableObject {
    public var nodes: [Node] = []
    public var calculationMode: CalculationMode = .ordinalFromRoot
    public var nodesSort: NodesSort = .none
    
    public var marginBetweenArcs: CGFloat = 1.0
    public var collapsedArcThickness: CGFloat = 10.0
    public var expandedArcThickness: CGFloat = 60.0
    public var innerRadius: CGFloat = 60.0

    /// Angle in degrees, start at the top and rotate clockwise
    public var startingAngle: Double = 0.0
    public var minimumArcAngleShown: ArcMinimumAngle = .showAll
    
    public var maximumRingsShownCount: UInt? = nil
    /// Rings passed this will be shown collapsed (to show more rings with less data)
    public var maximumExpandedRingsShownCount: UInt? = nil

    public init(nodes: [Node], calculationMode: CalculationMode = .ordinalFromRoot, nodesSort: NodesSort = .none)
}
```

```swift
/// The `Node` class holds the data shown in the diagram
public class Node: Identifiable {
    public let name: String
    public var children: [Node]? = nil
    public var value: Double? = nil
    
    public var showName: Bool = true
    public var image: UIImage? = nil
    public var backgroundColor: UIColor? = nil
    
    public init(name: String, showName: Bool = true, image: UIImage? = nil,
                value: Double? = nil, backgroundColor: UIColor? = nil, children: [Node]? = nil)
    }
}
```

```swift
public enum CalculationMode: Hashable {
    /// Default, values are not used. Divide the circle into equal parts from root. Child elements also divide their parents into equal parts.
    case ordinalFromRoot
    /// Values are not used. Elements at the last level (leaves), divide the circle into equal parts, the size of each parent depends on the number of its children.
    case ordinalFromLeaves
    /// The sizes of nodes depend on their values, so the value data field is required. The value of a parent node can exceed the sum of its child nodes values (when omitted or incomplete data).
    case parentDependent(totalValue: Double? = nil)
    /// This mode requires the value at the last level (leaves)
    case parentIndependent(totalValue: Double? = nil)
}
```

```swift
public enum NodesSort: Hashable {
    /// Default. Will preserve the provided order.
    case none
    /// Smaller node values first.
    case asc
    /// Larger node values first.
    case desc
}
```

```swift
public enum ArcMinimumAngle: Hashable {
    /// Default. Will show all arcs
    case showAll
    /// Group sibling arcs toguether if their angle is less than the desired value in degree
    case group(ifLessThan: Double)
    /// Hide arcs if their angle is less than the desired value in degree
    case hide(ifLessThan: Double)
}
```