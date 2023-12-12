## Routes
> /get-route/ 

method: GET  
takes: coordinates of start point and end point as arguments in url   
returns: best routes between the two points

```python
@app.get("/get-route/")
async def get_route(start_lat: float,
                    start_lon: float, 
                    dest_lat: float, 
                    dest_lon: float) -> Dict[Any, Any]:
```
-----------------------------
> /get-trails/ 

method: POST  
takes: user session key  
returns: trails owned by the user as [TrailJSON](TrailJson)

```python
@app.post("/get-trails/")
async def get_trails(session: SessionJSON) -> TrailJSON:
```
-----------------------------
> /add-trails/ 

method: POST  
takes: [TrailJSON](TrailJson)   
returns: [TrailJSON](TrailJson) with authenticated set to True if trail was added successfully 

```python
@app.post("/add-trail/")
async def add_trail(trail_json: TrailJSON) -> TrailJSON:
```
-----------------------------
> /get-user/ 

method: POST  
takes: [SessionJSON](SessionJson)   
returns: [UserJSON](UserJson) with authenticated set to True if authentication was successful 

```python
@app.post("/get-user/")
async def get_user(session_json: SessionJSON) -> UserJSON:
```
-----------------------------
> /login/ 

method: POST  
takes: [LoginJSON](LoginJson)   
returns: [UserJSON](UserJson) with authenticated set to True if authentication was successful 

```python
@app.post("/login/")
async def login(login_json: LoginJSON) -> UserJSON:
```
-----------------------------
> /register/ 

method: POST  
takes: [RegisterJSON](RegisterJson)   
returns: [UserJSON](UserJson) with authenticated set to True if authentication was successful 

```python
@app.post("/register/")
async def register(register_json: RegisterJSON) -> UserJSON:
```
-----------------------------