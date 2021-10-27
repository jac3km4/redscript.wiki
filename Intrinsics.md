## Intrinsics
Intrinsics are low-level operations that are natively supported in REDscript.

<table>
  <tr>
    <th>Intrinsic</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Equals</td>
    <td><code>(A, A) -> Bool</code></td>
    <td>Equality check (for references, enums, strings and booleans)</td>
  </tr>
  <tr>
    <td>NotEquals</td>
    <td><code>(A, A) -> Bool</code></td>
    <td>Inequality check (same as above)</td>
  </tr>
  <tr>
    <td>IsDefined</td>
    <td><code>(ref&lt;A&gt;) -> Bool</code><br/><code>(wref&lt;A&gt;) -> Bool</code></td>
    <td>Null check</td>
  </tr>
  <tr>
    <td>ToString</td>
    <td><code>(A) -> String</code></td>
    <td>String conversion</td>
  </tr>
  <tr>
    <td>EnumInt</td>
    <td><code>(A) -> Int32</code></td>
    <td>Enum-to-Int32 conversion</td>
  </tr>
  <tr>
    <td>IntEnum</td>
    <td><code>(Int32) -> A</code></td>
    <td>Int32-to-enum conversion</td>
  </tr>
  <tr>
    <td>ToVariant</td>
    <td><code>(A) -> Variant</code></td>
    <td>Variant constructor</td>
  </tr>
  <tr>
    <td>FromVariant</td>
    <td><code>(Variant) -> A</code></td>
    <td>Variant extractor (fails at runtime if the type does not match)</td>
  </tr>
  <tr>
    <td>ArraySize</td>
    <td><code>(array&lt;A&gt;) -> Int32</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayPush</td>
    <td><code>(array&lt;A&gt;, A) -> Void</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayPop</td>
    <td><code>(array&lt;A&gt;) -> A</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayClear</td>
    <td><code>(array&lt;A&gt;) -> Void</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayResize</td>
    <td><code>(array&lt;A&gt;, Int32) -> Void</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayFindFirst</td>
    <td><code>(array&lt;A&gt;, A) -> A</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayFindLast</td>
    <td><code>(array&lt;A&gt;, A) -> A</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayContains</td>
    <td><code>(array&lt;A&gt;, A) -> Bool</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayCount</td>
    <td><code>(array&lt;A&gt;, A) -> Int32</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayInsert</td>
    <td><code>(array&lt;A&gt;, Int32, A) -> Void</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayRemove</td>
    <td><code>(array&lt;A&gt;, A) -> Bool</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayGrow</td>
    <td><code>(array&lt;A&gt;, Int32) -> Void</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayErase</td>
    <td><code>(array&lt;A&gt;, Int32) -> Void</code></td>
    <td/>
  </tr>
  <tr>
    <td>ArrayLast</td>
    <td><code>(array&lt;A&gt;) -> A</code></td>
    <td/>
  </tr>
</table>
