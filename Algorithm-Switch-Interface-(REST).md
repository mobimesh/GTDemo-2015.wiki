This interface is an extension to the public REST interface of the controller. It allows to switch the used decision algorithm during a demonstration.

<table>
<tr>
<th width="240">Endpoint</th>
<th width="100">Method</th>
<th>Description</th>
</tr>

<tr>
<td><code>/api/algorithm</code></td>
<td>GET</td>
<td>Returns a list (names) of available algorithms.</td>
</tr>

<tr>
<td><code>/api/algorithm/selected</code></td>
<td>GET</td>
<td>Returns the currently selected algorithm.</td>
</tr>

<td><code>/api/algorithm/selected</code></td>
<td>PUT</td>
<td>Sets the algorithm that should be used by the backend.</td>
</tr>
</table>

### Messages
#### GET <code>/api/algorithm</code>
* Request: Empty
* Response:
```json
[
"SimpleNearestAp",
"GreedyMinActiveApsFullCoverage"
]
```

#### GET <code>/api/algorithm/selected</code>
* Request: Empty
* Response:
```json
{
    "selected": "GreedyMinActiveApsFullCoverage"
}
```

#### PUT <code>/api/algorithm/selected</code>
* Request:
```json
{
    "selected": "GreedyMinActiveApsFullCoverage"
}
```
* Response:
Code 204, Empty