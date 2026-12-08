# Mssql Version Compatible

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MSSQL Restore Version Compatibility</title>
<style>
  *, *::before, *::after { box-sizing: border-box; }
  body { margin: 0; padding: 1.5rem; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #fff; color: #1a1a1a; }
  @media (prefers-color-scheme: dark) {
    body { background: #1c1c1a; color: #e2e0d6; }
    th, td.label { background: #2a2a27; }
    .tab { border-color: #444; color: #aaa; }
    .tab.active { background: #2a2a27; color: #e2e0d6; border-color: #666; }
    .note { background: #0c2540; color: #85b7eb; border-color: #185fa5; }
    .rule-card { background: #1c1c1a; border-color: #333; }
    td.yes  { background: #173404; color: #C0DD97; }
    td.no   { background: #501313; color: #F09595; }
    td.self { background: #042C53; color: #85B7EB; }
    code { background: #2a2a27; }
  }
  h2 { font-size: 18px; font-weight: 500; margin: 0 0 4px; }
  .sub { font-size: 13px; color: #666; margin: 0 0 16px; }
  .tabs { display: flex; gap: 6px; margin-bottom: 16px; flex-wrap: wrap; }
  .tab { padding: 5px 16px; border-radius: 8px; border: 1px solid #ccc; background: transparent; color: #555; font-size: 13px; cursor: pointer; transition: all .15s; }
  .tab.active { background: #f1efe8; color: #1a1a1a; border-color: #888; font-weight: 500; }
  .panel { display: none; }
  .panel.active { display: block; }
  .tbl-wrap { overflow-x: auto; }
  table { border-collapse: collapse; width: 100%; min-width: 640px; }
  th, td { border: 0.5px solid #d3d1c7; padding: 7px 10px; text-align: center; font-size: 12px; }
  th { font-weight: 500; background: #f1efe8; color: #555; }
  td.label { text-align: left; font-weight: 500; background: #f1efe8; white-space: nowrap; }
  td.yes  { background: #EAF3DE; color: #3B6D11; font-weight: 500; }
  td.no   { background: #FCEBEB; color: #A32D2D; }
  td.self { background: #E6F1FB; color: #185FA5; font-weight: 500; }
  td.compat-note { color: #888; font-size: 11px; }
  .legend { display: flex; flex-wrap: wrap; gap: 12px; margin: 12px 0 0; font-size: 12px; color: #666; }
  .leg { display: flex; align-items: center; gap: 6px; }
  .dot { width: 12px; height: 12px; border-radius: 3px; flex-shrink: 0; }
  .note { margin: 14px 0 0; padding: 10px 14px; border-left: 3px solid #185fa5; background: #e6f1fb; color: #185fa5; font-size: 12px; line-height: 1.7; border-radius: 0 8px 8px 0; }
  code { background: #f1efe8; padding: 2px 6px; border-radius: 4px; font-size: 11px; font-family: 'Consolas', monospace; }
  .rule-card { margin-bottom: 10px; padding: 10px 14px; border: 0.5px solid #d3d1c7; border-radius: 8px; background: #fff; }
  .rule-title { font-size: 13px; font-weight: 500; margin-bottom: 4px; }
  .rule-body { font-size: 12px; color: #555; line-height: 1.6; }
</style>
</head>
<body>
<h2>SQL Server — Restore &amp; Compatibility Reference</h2>
<p class="sub">Backup source vs. target restore version · Compatibility levels · Key rules</p>

<div class="tabs">
  <button class="tab active" onclick="show('restore', this)">Restore Compatibility</button>
  <button class="tab" onclick="show('compat', this)">Compatibility Levels</button>
  <button class="tab" onclick="show('rules', this)">Rules &amp; Tips</button>
</div>

<div id="p-restore" class="panel active">
  <div class="tbl-wrap">
    <table>
      <thead>
        <tr>
          <th style="text-align:left">Backup from ↓ &nbsp;/&nbsp; Restore to →</th>
          <th>2008</th><th>2008 R2</th><th>2012</th><th>2014</th><th>2016</th><th>2017</th><th>2019</th><th>2022</th>
        </tr>
      </thead>
      <tbody id="restore-body"></tbody>
    </table>
  </div>
  <div class="legend">
    <span class="leg"><span class="dot" style="background:#639922"></span> Supported</span>
    <span class="leg"><span class="dot" style="background:#E24B4A"></span> Not supported</span>
    <span class="leg"><span class="dot" style="background:#378ADD"></span> Same version</span>
  </div>
  <div class="note">⚠ SQL Server does <strong>not</strong> support restoring a backup to an <em>older</em> version. You can only restore to the same version or newer. Backups from older versions may require upgrading through intermediate versions for very large gaps.</div>
</div>

<div id="p-compat" class="panel">
  <div class="tbl-wrap">
    <table>
      <thead>
        <tr>
          <th style="text-align:left">SQL Server Version</th>
          <th>Default Compat Level</th>
          <th>Supported Compat Levels</th>
          <th>Internal Version</th>
        </tr>
      </thead>
      <tbody id="compat-body"></tbody>
    </table>
  </div>
  <div class="note">After restoring a backup, the database retains its original compatibility level. You can manually change it with:<br><br>
  <code>ALTER DATABASE [db] SET COMPATIBILITY_LEVEL = 160</code></div>
</div>

<div id="p-rules" class="panel">
  <div id="rules-list"></div>
</div>

<script>
const versions = ['2008','2008 R2','2012','2014','2016','2017','2019','2022'];

function show(id, btn) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('p-' + id).classList.add('active');
  btn.classList.add('active');
}

const tbody = document.getElementById('restore-body');
versions.forEach((ver, ri) => {
  const tr = document.createElement('tr');
  const lbl = document.createElement('td');
  lbl.className = 'label';
  lbl.textContent = 'SQL Server ' + ver;
  tr.appendChild(lbl);
  versions.forEach((_, ci) => {
    const td = document.createElement('td');
    if (ci === ri)    { td.className = 'self'; td.textContent = '✓'; }
    else if (ci > ri) { td.className = 'yes';  td.textContent = '✓'; }
    else              { td.className = 'no';   td.textContent = '✗'; }
    tr.appendChild(td);
  });
  tbody.appendChild(tr);
});

const compatData = [
  ['2008',    100, '80, 90, 100',   '655'],
  ['2008 R2', 100, '80, 90, 100',   '661'],
  ['2012',    110, '90, 100, 110',  '706'],
  ['2014',    120, '100, 110, 120', '782'],
  ['2016',    130, '100–130',       '852'],
  ['2017',    140, '100–140',       '869'],
  ['2019',    150, '100–150',       '904'],
  ['2022',    160, '100–160',       '957'],
];
const cbody = document.getElementById('compat-body');
compatData.forEach(([v, def, range, intv]) => {
  const tr = document.createElement('tr');
  tr.innerHTML = `<td class="label">SQL Server ${v}</td>
    <td><strong>${def}</strong></td>
    <td>${range}</td>
    <td class="compat-note">${intv}</td>`;
  cbody.appendChild(tr);
});

const rules = [
  { icon:'🔒', title:'No downgrade restores', body:'A backup can only be restored to the same or a newer SQL Server version. Restoring to an older version is not supported and will fail.' },
  { icon:'📋', title:'Compatibility level is preserved', body:'After restore, the database keeps its original compatibility level. This may affect query optimizer behavior. Change it explicitly if needed.' },
  { icon:'🗜️', title:'Backup compression', body:'Backups compressed on SQL Server 2008+ Enterprise can be restored on Standard/Express with SQL Server 2016 SP1+. Compression must be available on the target edition.' },
  { icon:'🔐', title:'TDE (Transparent Data Encryption)', body:'TDE-encrypted backups require the same certificate and private key on the target server. Always back up the certificate before migrating.' },
  { icon:'📦', title:'Filegroup / partial backups', body:'Partial restores (piecemeal) require the same or newer version. The primary filegroup must be restored first.' },
  { icon:'🔁', title:'Log shipping & AlwaysOn', body:'Secondary replicas must run the same SQL Server version (or newer for readable secondaries in some configs). Version mismatch blocks log restore.' },
  { icon:'📂', title:'System databases (master, msdb)', body:'System databases can only be restored to the exact same SQL Server version and build. Cross-version restore of system DBs is not supported.' },
  { icon:'🧬', title:'CLR assemblies & deprecated features', body:'After restore to a newer version, CLR assemblies or features deprecated in the target version may cause errors. Validate after restore.' },
];
const rl = document.getElementById('rules-list');
rules.forEach(r => {
  const d = document.createElement('div');
  d.className = 'rule-card';
  d.innerHTML = `<div class="rule-title">${r.icon} ${r.title}</div>
    <div class="rule-body">${r.body}</div>`;
  rl.appendChild(d);
});
</script>
</body>
</html>
```
