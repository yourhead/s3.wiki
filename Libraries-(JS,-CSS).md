## Standard Libraries

Following Standard Libraries can be used and references inside the Info.plist in the following way:

```	
<key>libraries</key>
<array>
	<dict>
		<key>name</key>
		<string>query</string>
	</dict>
</array>
```


## Custom Libraries

S3 supports usage of custom libraries. This page should act as reference for library definitions shared among different developers. See also [https://github.com/yourhead/VelocityDemo](https://github.com/yourhead/VelocityDemo).

Use [https://github.com/google/closure-compiler](https://github.com/google/closure-compiler) for minimizing js files if not available at source. Online service: **[http://closure-compiler.appspot.com/home](http://closure-compiler.appspot.com/home)**

**Velocity** (Accelerated JavaScript animation), source: [https://github.com/julianshapiro/velocity](https://github.com/julianshapiro/velocity)
- name: Velocity
- type: js
- filename: velocity.min.js
- async: no
- scope: page