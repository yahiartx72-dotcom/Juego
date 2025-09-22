
Action: view_bulk --path-list /app/frontend/src/components/InventoryPanel.jsx,/app/frontend/src/components/PrestigePanel.jsx
Observation: /app/frontend/src/components/InventoryPanel.jsx:
1|import React, { useState } from 'react';
2|import { Button } from './ui/button';
3|import { Card, CardContent, CardHeader, CardTitle } from './ui/card';
4|import { Badge } from './ui/badge';
5|import { Tabs, TabsContent, TabsList, TabsTrigger } from './ui/tabs';
6|import { Package, Sparkles, Zap, Shield, Wind } from 'lucide-react';
7|import { eggTypes, rarityColors } from '../mock';
8|
9|const InventoryPanel = ({ inventory, onMixEggs, shells }) => {
10|  const [selectedEggs, setSelectedEggs] = useState([]);
11|
12|  const toggleEggSelection = (eggId) => {
13|    if (selectedEggs.includes(eggId)) {
14|      setSelectedEggs(selectedEggs.filter(id => id !== eggId));
15|    } else if (selectedEggs.length < 3) {
16|      setSelectedEggs([...selectedEggs, eggId]);
17|    }
18|  };
19|
20|  const handleMixEggs = () => {
21|    if (selectedEggs.length >= 1 && shells >= selectedEggs.length) {
22|      onMixEggs(selectedEggs);
23|      setSelectedEggs([]);
24|    }
25|  };
26|
27|  const getTypeIcon = (type) => {
28|    switch (type) {
29|      case 'fire': return <Zap className="w-4 h-4" />;
30|      case 'water': return <Sparkles className="w-4 h-4" />;
31|      case 'air': return <Wind className="w-4 h-4" />;
32|      case 'earth': return <Shield className="w-4 h-4" />;
33|      case 'cosmic': return <Sparkles className="w-4 h-4" />;
34|      case 'mythological': return <Sparkles className="w-4 h-4" />;
35|      default: return <Package className="w-4 h-4" />;
36|    }
37|  };
38|
39|  const formatDate = (timestamp) => {
40|    return new Date(timestamp).toLocaleDateString();
41|  };
42|
43|  return (
44|    <div className="bg-white rounded-xl shadow-lg p-6">
45|      <div className="flex items-center justify-between mb-6">
46|        <div className="flex items-center">
47|          <Package className="w-6 h-6 text-purple-600 mr-2" />
48|          <h2 className="text-2xl font-bold text-gray-800">Inventory</h2>
49|        </div>
50|        <Badge variant="outline" className="text-lg px-3 py-1">
51|          {inventory.length} Eggs
52|        </Badge>
53|      </div>
54|
55|      <Tabs defaultValue="collection" className="w-full">
56|        <TabsList className="grid w-full grid-cols-2">
57|          <TabsTrigger value="collection">Collection</TabsTrigger>
58|          <TabsTrigger value="mixing">Mix Eggs</TabsTrigger>
59|        </TabsList>
60|        
61|        <TabsContent value="collection" className="space-y-4">
62|          <div className="grid gap-4 max-h-96 overflow-y-auto">
63|            {inventory.map(egg => (
64|              <Card key={egg.id} className="transition-all duration-200 hover:shadow-md">
65|                <CardHeader className="pb-3">
66|                  <div className="flex justify-between items-start">
67|                    <div className="flex items-center">
68|                      {getTypeIcon(egg.type)}
69|                      <CardTitle className="text-lg ml-2">{egg.name}</CardTitle>
70|                    </div>
71|                    <Badge 
72|                      style={{ backgroundColor: rarityColors[egg.rarity] }}
73|                      className="text-white"
74|                    >
75|                      {egg.rarity}
76|                    </Badge>
77|                  </div>
78|                </CardHeader>
79|                
80|                <CardContent>
81|                  <p className="text-sm text-gray-600 mb-3">{egg.objective}</p>
82|                  <div className="flex justify-between text-xs text-gray-500">
83|                    <span>Type: {egg.type}</span>
84|                    <span>Mixed: {formatDate(egg.mixedAt)}</span>
85|                  </div>
86|                  <div className="grid grid-cols-3 gap-2 mt-3">
87|                    <div className="text-center">
88|                      <div className="text-sm font-semibold text-red-500">{egg.attributes.power}</div>
89|                      <div className="text-xs text-gray-400">Power</div>
90|                    </div>
91|                    <div className="text-center">
92|                      <div className="text-sm font-semibold text-blue-500">{egg.attributes.speed}</div>
93|                      <div className="text-xs text-gray-400">Speed</div>
94|                    </div>
95|                    <div className="text-center">
96|                      <div className="text-sm font-semibold text-purple-500">{egg.attributes.magic}</div>
97|                      <div className="text-xs text-gray-400">Magic</div>
98|                    </div>
99|                  </div>
100|                </CardContent>
101|              </Card>
102|            ))}
103|          </div>
104|        </TabsContent>
105|        
106|        <TabsContent value="mixing" className="space-y-4">
107|          <div className="bg-gradient-to-r from-purple-50 to-pink-50 p-4 rounded-lg">
108|            <h3 className="font-semibold mb-2">Egg Mixing</h3>
109|            <p className="text-sm text-gray-600 mb-3">
110|              Select 1-3 eggs to mix them together and create a new creature!
111|              Each mix costs 1 Shell per egg.
112|            </p>
113|            
114|            <div className="flex items-center justify-between">
115|              <div className="text-sm">
116|                Selected: {selectedEggs.length}/3 eggs
117|                {selectedEggs.length > 0 && (
118|                  <span className="ml-2 text-purple-600">
119|                    Cost: {selectedEggs.length} Shells
120|                  </span>
121|                )}
122|              </div>
123|              
124|              <Button
125|                onClick={handleMixEggs}
126|                disabled={selectedEggs.length === 0 || shells < selectedEggs.length}
127|                className="bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600"
128|              >
129|                Mix Eggs
130|              </Button>
131|            </div>
132|          </div>
133|          
134|          <div className="grid gap-3 max-h-80 overflow-y-auto">
135|            {inventory.map(egg => (
136|              <Card 
137|                key={egg.id} 
138|                className={`cursor-pointer transition-all duration-200 ${
139|                  selectedEggs.includes(egg.id) 
140|                    ? 'ring-2 ring-purple-500 bg-purple-50' 
141|                    : 'hover:shadow-md'
142|                }`}
143|                onClick={() => toggleEggSelection(egg.id)}
144|              >
145|                <CardContent className="p-4">
146|                  <div className="flex justify-between items-center">
147|                    <div className="flex items-center">
148|                      {getTypeIcon(egg.type)}
149|                      <span className="font-medium ml-2">{egg.name}</span>
150|                    </div>
151|                    <Badge 
152|                      style={{ backgroundColor: rarityColors[egg.rarity] }}
153|                      className="text-white"
154|                    >
155|                      {egg.rarity}
156|                    </Badge>
157|                  </div>
158|                </CardContent>
159|              </Card>
160|            ))}
161|          </div>
162|        </TabsContent>
163|      </Tabs>
164|    </div>
165|  );
166|};
167|
168|export default InventoryPanel;


/app/frontend/src/components/PrestigePanel.jsx:
1|import React from 'react';
2|import { Button } from './ui/button';
3|import { Card, CardContent, CardHeader, CardTitle } from './ui/card';
4|import { Badge } from './ui/badge';
5|import { Crown, Star, Zap } from 'lucide-react';
6|
7|const PrestigePanel = ({ stats, prestigeRequirement, canPrestige, onPrestige }) => {
8|  const progress = (stats.totalClicks / prestigeRequirement) * 100;
9|
10|  return (
11|    <div className="bg-gradient-to-br from-yellow-50 to-orange-50 rounded-xl shadow-lg p-6 border-2 border-yellow-200">
12|      <div className="flex items-center mb-6">
13|        <Crown className="w-6 h-6 text-yellow-600 mr-2" />
14|        <h2 className="text-2xl font-bold text-gray-800">Prestige System</h2>
15|      </div>
16|      
17|      <Card className="border-yellow-200">
18|        <CardHeader>
19|          <div className="flex justify-between items-center">
20|            <CardTitle className="flex items-center text-xl">
21|              <Star className="w-5 h-5 text-yellow-500 mr-2" />
22|              Hatch (Prestige)
23|            </CardTitle>
24|            <Badge className="bg-yellow-500 text-white">
25|              {stats.sacredEggs} Sacred Eggs
26|            </Badge>
27|          </div>
28|        </CardHeader>
29|        
30|        <CardContent>
31|          <div className="space-y-4">
32|            <div>
33|              <p className="text-sm text-gray-600 mb-2">
34|                Reset your progress to gain Sacred Eggs that multiply your earnings!
35|              </p>
36|              <p className="text-sm font-medium text-purple-600">
37|                Each Sacred Egg gives +10% to all Yolko gains
38|              </p>
39|            </div>
40|            
41|            <div>
42|              <div className="flex justify-between text-sm mb-2">
43|                <span>Progress to next prestige</span>
44|                <span>{stats.totalClicks.toLocaleString()} / {prestigeRequirement.toLocaleString()}</span>
45|              </div>
46|              <div className="w-full bg-gray-200 rounded-full h-3">
47|                <div 
48|                  className="bg-gradient-to-r from-yellow-400 to-orange-500 h-3 rounded-full transition-all duration-300"
49|                  style={{ width: `${Math.min(progress, 100)}%` }}
50|                />
51|              </div>
52|              <p className="text-xs text-gray-500 mt-1">{progress.toFixed(1)}% complete</p>
53|            </div>
54|            
55|            <div className="flex items-center justify-between pt-4 border-t">
56|              <div className="text-sm">
57|                <div className="font-semibold text-green-600">Current multiplier:</div>
58|                <div className="flex items-center">
59|                  <Zap className="w-4 h-4 text-yellow-500 mr-1" />
60|                  <span>+{stats.sacredEggs * 10}% Yolko gains</span>
61|                </div>
62|              </div>
63|              
64|              <Button
65|                onClick={onPrestige}
66|                disabled={!canPrestige}
67|                className={`${
68|                  canPrestige
69|                    ? 'bg-gradient-to-r from-yellow-500 to-orange-500 hover:from-yellow-600 hover:to-orange-600'
70|                    : ''
71|                }`}
72|              >
73|                {canPrestige ? 'Hatch Now!' : `Need ${(prestigeRequirement - stats.totalClicks).toLocaleString()} more clicks`}
74|              </Button>
75|            </div>
76|          </div>
77|        </CardContent>
78|      </Card>
79|    </div>
80|  );
81|};
82|
83|export default PrestigePanel;



