### Account System
* 登入 /login
* 註冊 /signup

### RESTful
| Action | Method | URL |
| ------------- | ------------- | ------------- |
| findAll | GET | /api/posts |
| findById | GET | /api/posts/:id |
| create | POST | /api/posts |
| delete | DELETE | /api/posts/:id |
| update | PUT | /api/posts/:id |

const boarder = epilogue.resource({
  model: Boarder,
  endpoints: ["/api/boarder", "/api/boarder/:id"]
});

const account = epilogue.resource({
  model: Account,
  endpoints: ["/api/account", "/api/account/:id"]
});

const role = epilogue.resource({
  model: Role,
  endpoints: ["/api/role", "/api/role/:id"]
});

const account_role = epilogue.resource({
  model: Account_role,
  endpoints: ["/api/account_role", "/api/account_role/:id"]
});

const malfunction = epilogue.resource({
  model: Malfunction,
  endpoints: ["/api/malfunction", "/api/malfunction/:id"]
});

const processing = epilogue.resource({
  model: Processing,
  endpoints: ["/api/processing", "/api/processing/:id"]
});

const apply = epilogue.resource({
  model: Apply,
  endpoints: ["/api/apply", "/api/apply/:id"]
});

const net_switch = epilogue.resource({
  model: Switch,
  endpoints: ["/api/switch", "/api/switch/:id"]
});

const sweep = epilogue.resource({
  model: Sweep,
  endpoints: ["/api/sweep", "/api/sweep/:id"]
});

const cabinet = epilogue.resource({
  model: Cabinet,
  endpoints: ["/api/cabinet", "/api/cabinet/:id"]
});

const vendor = epilogue.resource({
  model: Vendor,
  endpoints: ["/api/vendor", "/api/vendor/:id"]
});
