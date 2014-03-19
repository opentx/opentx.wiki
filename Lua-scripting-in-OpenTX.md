Exemple 1: Delta mix

`local inputs = {`
                 `{ "Aileron", SOURCE },`
                 `{ "Elevator", SOURCE },`
                 `{ "Ail. ratio", VALUE, -100, 100, 0 },`
                 `{ "Ele. ratio", VALUE, -100, 100, 0 }`
               `}`
                 
`local outputs = { "Elv1", "Elv2" }`

`local function run(input1, input2, ratio1, ratio2)`
  `value1 = (getValue(input1) * ratio1) / 100`
  `value2 = (getValue(input2) * ratio2) / 100`
  `elevon1 = value1 + value2`
  `elevon2 = value1 - value2`
  `return elevon1, elevon2`
`end`

`return { input=inputs, output=outputs, run=run }`
