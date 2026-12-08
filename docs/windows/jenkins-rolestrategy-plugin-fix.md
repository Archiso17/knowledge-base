# Jenkins Role Strategy Plugin Fix - Upgrade Recovery

## Issue
After upgrading Jenkins plugins, Jenkins failed to start with:
```
com.thoughtworks.xstream.mapper.CannotResolveClassException: 
com.michelin.cio.hudson.plugins.rolestrategy.RoleBasedAuthorizationStrategy
```
**Jenkins Version:** 2.440.2  
**Error Location:** `E:\Jenkins\.jenkins\config.xml` line 13

## Root Cause
The **Role-based Authorization Strategy** plugin (by Michelin) was either:
- Uninstalled/disabled during upgrade
- Upgraded to incompatible version
- JAR file corrupted/missing

## Solution Applied

### Emergency Workaround (to get Jenkins running)
1. Stop Jenkins
2. Edit `E:\Jenkins\.jenkins\config.xml`
3. comment the `<authorizationStrategy>` block with:
```xml
<!--<authorizationStrategy class="hudson.security.GlobalMatrixAuthorizationStrategy">
  <permission>hudson.model.Hudson.Administer:admin</permission>
</authorizationStrategy>
-->
```
4. Start Jenkins

### Permanent Fix
1. Upgrade Jenkins to **2.452.1 LTS** (2024.05 line) as well as JDK 25.x LTS
2. Upgrade all plugins via **Manage Jenkins → Plugin Manager**
3. Role Strategy plugin automatically installed compatible version (3.2.0+)
4. Restore Role-based authorization:
   - **Manage Jenkins → Security → Authorization** → Select **Role-based strategy**
   - **Manage Jenkins → Manage and Assign Roles** → Verify/recreate roles

## Prevention for Future Upgrades

### Option 1: Configuration as Code (JCasC)
```yaml
plugins:
  - role-strategy:3.2.0
  - matrix-auth:3.1.2
```

### Option 2: Pre-upgrade Checklist
- [ ] Backup `config.xml`
- [ ] Enable "Rollback" for critical plugins in Plugin Manager → Advanced
- [ ] Test in staging instance first
- [ ] Check plugin compatibility matrix: https://plugins.jenkins.io/role-strategy/

### Option 3: Plugin Installation Manager Tool
```bash
jenkins-plugin-cli --plugins role-strategy:3.2.0 --jenkins-version 2.452.1
```

## Key Files
| File | Purpose |
|------|---------|
| `E:\Jenkins\.jenkins\config.xml` | Main Jenkins config (authorization strategy) |
| `E:\Jenkins\.jenkins\plugins\role-strategy\` | Role Strategy plugin files |
| `E:\Jenkins\.jenkins\plugins\role-strategy.jpi` | Plugin JAR |

## References
- [Role Strategy Plugin](https://plugins.jenkins.io/role-strategy/)
- [Jenkins LTS Release Line](https://www.jenkins.io/download/lts/)
- [JCasC Documentation](https://github.com/jenkinsci/configuration-as-code-plugin)

---
*Resolved: 2026-09-01 | Jenkins 2.452.1 LTS*
