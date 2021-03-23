# Components HTML structure:

## 1. Checkbox

`        <label class="container" for="checkboxid">Test:
            <input type="checkbox" id="checkboxid" checked>
            <span class="checkmark"></span>
        </label>`

## 2. Table
`<table id="customTable" class="pointer">
            <thead>
                <tr>
                    <th onclick="sortTable(0)">Name</th>
                    <th onclick="sortTable(1)">Age</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Max</td>
                    <td>22</td>
                </tr>
                <tr>
                    <td>Ben</td>
                    <td>31</td>
                </tr>
                <tr>
                    <td>Anna</td>
                    <td>42</td>
                </tr>
            </tbody>
        </table>`

## 3. Collapsible
`        <button class="collapsible">Collapsible</button>
        <div class="collapsiblecontent">
            <h1>Test</h1>
            <p>Lol</p>
        </div>`

## 4. File-input
`        <input type="file" name="file" id="file" class="inputfile" data-multiple-caption="{count} files selected" multiple/> <!--  data-multiple-caption="{count} files selected" multiple   -->
        <label for="file"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="17" viewBox="0 0 20 17"><path d="M10 0l-5.2 4.9h3.3v5.1h3.8v-5.1h3.3l-5.2-4.9zm9.3 11.5l-3.2-2.1h-2l3.4 2.6h-3.5c-.1 0-.2.1-.2.1l-.8 2.3h-6l-.8-2.2c-.1-.1-.1-.2-.2-.2h-3.6l3.4-2.6h-2l-3.2 2.1c-.4.3-.7 1-.6 1.5l.6 3.1c.1.5.7.9 1.2.9h16.3c.6 0 1.1-.4 1.3-.9l.6-3.1c.1-.5-.2-1.2-.7-1.5z"></path></svg>
            <span>search</span>
        </label> `

## 5. Tags
`<div name="tagName" class="tags-input" data-name="tags-input"></div>`

## 6. Tooltip
`        <div class="tooltip">Hover over me
            <span class="tooltiptext">Tooltip text</span>
        </div>`

## 7. Custom Select
`<div class="custom-select" style="width:100%;">
            <input type="hidden" onchange="Test(this.value)"/>
            <select>
                <option value="0">Select color:</option>
                <option value="1">Red</option>
                <option value="2">Blue</option>
                <option value="3">Cyan</option>
                <option value="4">Orange</option>
                <option value="5">Purple</option>
                <option value="6">Black</option>
                <option value="7">White</option>
                <option value="8">Yellow</option>
                <option value="9">Green</option>
                <option value="10">light blue</option>
                <option value="11">light green</option>
            </select>
        </div>`
