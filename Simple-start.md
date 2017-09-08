## 1.  Create tables
```java
...

import java.io.Serializable;
import org.zapto.maniak.aorm.annotation.*;
import org.zapto.maniak.aorm.table.*;

@Table
public class User implements Serializable {
	
	@RowId
	private long id;
	
	@Column(nullable = false, unique = true)
	private String login;
	
	@Column(nullable = false)
	private byte[] passwordHash;
	
	@Column(nullable = false, unique = true, collate = Collate.NOCASE)
	private String name;
...
```
## 2. Use

```java
...
import org.zapto.maniak.aorm.table.*;
...
User u = new User();
...
TableHelper h = new TableHelper(this);
long id = h.insert(u);
...
Iterator<User> i = h.query(User.class, null);
...
```