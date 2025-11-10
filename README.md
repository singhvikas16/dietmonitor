<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Diet Tracker - Vikas & Supriya</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
        input[type="range"]::-webkit-slider-thumb { -webkit-appearance: none; appearance: none; width: 20px; height: 20px; background: #10b981; border-radius: 50%; cursor: pointer; }
        input[type="range"]::-moz-range-thumb { width: 20px; height: 20px; background: #10b981; border-radius: 50%; cursor: pointer; border: none; }
        input[type="range"] { -webkit-appearance: none; appearance: none; width: 100%; height: 6px; border-radius: 5px; background: #e5e7eb; outline: none; }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;

        // SVG Icons
        const CheckCircle2 = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
        );

        const Circle = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="10" strokeWidth={2} />
            </svg>
        );

        const TrendingDown = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M13 17h8m0 0V9m0 8l-8-8-4 4-6-6" />
            </svg>
        );

        const Calendar = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
        );

        const User = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
        );

        const Utensils = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 3v18h2V3m4 0v8h2V3m4 0v18h2V3" />
            </svg>
        );

        const Droplet = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 2.69l5.66 5.66a8 8 0 11-11.31 0z" />
            </svg>
        );

        const Activity = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M22 12h-4l-3 9L9 3l-3 9H2" />
            </svg>
        );

        const ChevronDown = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M19 9l-7 7-7-7" />
            </svg>
        );

        const ChevronUp = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M5 15l7-7 7 7" />
            </svg>
        );

        const Flame = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M17.657 18.657A8 8 0 016.343 7.343S7 9 9 10c0-2 .5-5 2.986-7C14 5 16.09 5.777 17.656 7.343A7.975 7.975 0 0120 13a7.975 7.975 0 01-2.343 5.657z" />
            </svg>
        );

        const Target = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="10" strokeWidth={2} />
                <circle cx="12" cy="12" r="6" strokeWidth={2} />
                <circle cx="12" cy="12" r="2" strokeWidth={2} />
            </svg>
        );

        const BarChart3 = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M18 20V10m-6 10V4m-6 16v-6" />
            </svg>
        );

        const Trophy = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 9H4.5a2.5 2.5 0 010-5H6m12 5h1.5a2.5 2.5 0 000-5H18M6 9v10a2 2 0 002 2h8a2 2 0 002-2V9M6 9h12m-6 0v10" />
            </svg>
        );

        const Pizza = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 2L2 22l10-5 10 5L12 2z" />
            </svg>
        );

        // Complete Meal Database
        const mealDatabase = {
            earlyMorning: [
                { name: "Green Tea", calories: 2, benefits: "Boosts metabolism" },
                { name: "Black Coffee (no sugar)", calories: 5, benefits: "Fat burning aid" },
                { name: "Lemon Water (warm)", calories: 6, benefits: "Detox, aids digestion" },
                { name: "Herbal Tea (chamomile/ginger)", calories: 3, benefits: "Anti-inflammatory" },
                { name: "Apple Cider Vinegar Water (1 tbsp)", calories: 3, benefits: "Blood sugar control" },
                { name: "Turmeric Milk (no sugar)", calories: 80, benefits: "Anti-inflammatory, immunity" }
            ],
            breakfast: [
                { name: "Scrambled eggs (2) + spinach + tomatoes + whole grain toast (1)", calories: 320, protein: "24g", benefits: "High protein, keeps you full" },
                { name: "Overnight oats (40g) + almond milk + chia seeds + berries", calories: 285, protein: "12g", benefits: "High fiber, slow energy release" },
                { name: "Vegetable omelette (2 eggs) + bell peppers + onions", calories: 250, protein: "18g", benefits: "Low carb, nutrient dense" },
                { name: "Moong dal chilla (2) + mint chutney", calories: 240, protein: "15g", benefits: "High protein, light on stomach" },
                { name: "Greek yogurt (150g) + mixed nuts (10) + honey (1 tsp)", calories: 290, protein: "20g", benefits: "Probiotic, good fats" },
                { name: "Poha (vegetable loaded, light oil)", calories: 250, protein: "8g", benefits: "Easy to digest, energizing" },
                { name: "Besan chilla (2) + paneer filling", calories: 310, protein: "22g", benefits: "High protein, gluten free" },
                { name: "Smoothie bowl: banana + spinach + protein powder + almond butter", calories: 340, protein: "28g", benefits: "Complete meal, nutrient packed" },
                { name: "Upma with vegetables + peanuts", calories: 265, protein: "9g", benefits: "Traditional, filling" },
                { name: "Ragi dosa (2) + sambar + coconut chutney", calories: 280, protein: "12g", benefits: "High calcium, finger millet" },
                { name: "Masala oats with vegetables", calories: 245, protein: "10g", benefits: "Quick, fiber rich" },
                { name: "Paneer bhurji + 1 multigrain toast", calories: 335, protein: "26g", benefits: "High protein vegetarian" }
            ],
            midMorningSnack: [
                { name: "Apple + 10 almonds", calories: 145, protein: "4g", benefits: "Healthy fats, fiber" },
                { name: "Greek yogurt (100g) + cucumber slices", calories: 95, protein: "10g", benefits: "Low calorie, filling" },
                { name: "Boiled egg (1) + orange", calories: 140, protein: "8g", benefits: "Vitamin C + protein" },
                { name: "Roasted chana (30g)", calories: 110, protein: "6g", benefits: "Crunchy, satisfying" },
                { name: "Mixed fruit bowl (apple, papaya, berries)", calories: 120, protein: "2g", benefits: "Antioxidants, vitamins" },
                { name: "Protein shake (whey 25g + water)", calories: 110, protein: "24g", benefits: "Quick protein boost" },
                { name: "Cottage cheese (50g) + cherry tomatoes", calories: 85, protein: "7g", benefits: "Low calorie, high protein" },
                { name: "Banana + 6 walnuts", calories: 155, protein: "3g", benefits: "Omega-3, potassium" },
                { name: "Roasted makhana (foxnuts) 40g", calories: 125, protein: "4g", benefits: "Crunchy, low calorie" },
                { name: "Pear + handful of pumpkin seeds", calories: 135, protein: "5g", benefits: "Zinc, magnesium" }
            ],
            lunch: [
                { name: "Grilled chicken (150g) + quinoa (1 cup) + steamed broccoli", calories: 480, protein: "48g", benefits: "Complete protein, complex carbs" },
                { name: "Dal (1 bowl) + 2 chapati + sabji + salad", calories: 420, protein: "18g", benefits: "Balanced Indian meal" },
                { name: "Brown rice (3/4 cup) + rajma curry + cucumber salad", calories: 445, protein: "16g", benefits: "Plant protein, filling" },
                { name: "Grilled fish (150g) + sweet potato (small) + mixed veggies", calories: 410, protein: "42g", benefits: "Omega-3, vitamin A" },
                { name: "Chickpea salad + kala chana + mixed greens + olive oil", calories: 385, protein: "15g", benefits: "High fiber, heart healthy" },
                { name: "Chicken sandwich (whole wheat) + avocado + lettuce + tomato", calories: 425, protein: "35g", benefits: "Healthy fats, portable" },
                { name: "Paneer tikka (100g) + mint chutney + mixed salad + 1 chapati", calories: 460, protein: "28g", benefits: "High protein vegetarian" },
                { name: "Egg curry (2 eggs) + brown rice (1/2 cup) + raita", calories: 440, protein: "22g", benefits: "Complete nutrition" },
                { name: "Chole (chickpea curry) + 2 chapati + onion salad", calories: 455, protein: "19g", benefits: "Protein rich, traditional" },
                { name: "Grilled tofu (150g) + stir-fried mixed vegetables + quinoa", calories: 390, protein: "28g", benefits: "Vegan protein, low calorie" },
                { name: "Mutton curry (lean, 100g) + 1 chapati + mixed salad", calories: 485, protein: "32g", benefits: "Iron rich, occasional treat" },
                { name: "Fish curry (150g) + brown rice (1/2 cup) + steamed cabbage", calories: 425, protein: "38g", benefits: "Bengali style, healthy" }
            ],
            afternoonSnack: [
                { name: "Carrot sticks + hummus (2 tbsp)", calories: 110, protein: "4g", benefits: "Fiber rich, satisfying" },
                { name: "Roasted makhana (foxnuts) (30g)", calories: 95, protein: "3g", benefits: "Low calorie, crunchy" },
                { name: "Green tea + 2 whole grain crackers + cucumber", calories: 75, protein: "2g", benefits: "Light, metabolism boost" },
                { name: "Paneer cubes (50g) + cherry tomatoes", calories: 125, protein: "9g", benefits: "Protein rich, low carb" },
                { name: "Sprouted moong (1/2 cup) + lemon + spices", calories: 100, protein: "7g", benefits: "Living food, enzymes" },
                { name: "Buttermilk (1 glass) + roasted jeera", calories: 60, protein: "3g", benefits: "Probiotic, cooling" },
                { name: "Apple slices + peanut butter (1 tbsp)", calories: 155, protein: "4g", benefits: "Sustained energy" },
                { name: "Boiled egg white (2) + cucumber", calories: 70, protein: "7g", benefits: "Pure protein, zero fat" },
                { name: "Roasted chana (40g) + green tea", calories: 145, protein: "8g", benefits: "Filling, traditional" },
                { name: "Mixed nuts (15g) + dates (2)", calories: 165, protein: "4g", benefits: "Natural energy, healthy fats" },
                { name: "Bhel puri (homemade, light) 1 small bowl", calories: 180, protein: "5g", benefits: "Occasional craving fix" }
            ],
            dinner: [
                { name: "Grilled chicken (150g) + large mixed salad + olive oil dressing", calories: 340, protein: "46g", benefits: "High protein, low carb" },
                { name: "Baked fish (150g) + steamed vegetables + lemon", calories: 310, protein: "42g", benefits: "Omega-3, light dinner" },
                { name: "Palak paneer (light) + 1 chapati + cucumber raita", calories: 380, protein: "22g", benefits: "Iron rich, satisfying" },
                { name: "Grilled tofu (150g) + stir-fried veggies + brown rice (1/2 cup)", calories: 365, protein: "24g", benefits: "Plant-based protein" },
                { name: "Chicken soup (homemade) + mixed vegetable salad", calories: 280, protein: "32g", benefits: "Warm, comforting, low calorie" },
                { name: "Egg white omelette (3 whites) + mushrooms + spinach + salad", calories: 195, protein: "21g", benefits: "Very low calorie, filling" },
                { name: "Dal (1 bowl) + 1 chapati + cucumber + tomato salad", calories: 320, protein: "14g", benefits: "Light, traditional" },
                { name: "Grilled prawns (150g) + zucchini noodles + tomato sauce", calories: 295, protein: "38g", benefits: "Low carb, high protein" },
                { name: "Tandoori chicken (150g, no skin) + mixed green salad", calories: 285, protein: "44g", benefits: "Flavorful, lean protein" },
                { name: "Vegetable khichdi + curd + papad", calories: 330, protein: "12g", benefits: "Comfort food, easy to digest" },
                { name: "Grilled salmon (150g) + asparagus + cherry tomatoes", calories: 355, protein: "40g", benefits: "Premium omega-3, anti-aging" },
                { name: "Moong dal chilla (2) + mint chutney + salad", calories: 260, protein: "16g", benefits: "Light, protein rich dinner" }
            ],
            cheatMeals: [
                { name: "Pizza (2 slices) + side salad", calories: 620, protein: "24g", benefits: "Enjoy guilt-free once a week!" },
                { name: "Burger + small fries", calories: 780, protein: "28g", benefits: "Occasional treat" },
                { name: "Biryani (1 plate) + raita", calories: 650, protein: "22g", benefits: "Weekend special" },
                { name: "Pasta (1 bowl) + garlic bread", calories: 720, protein: "20g", benefits: "Carb loading day" },
                { name: "Dosa (2) + sambar + chutney + vada (1)", calories: 580, protein: "16g", benefits: "South Indian feast" },
                { name: "Chole bhature (1 set)", calories: 620, protein: "18g", benefits: "Sunday indulgence" },
                { name: "Pav bhaji (2 pav) + butter", calories: 560, protein: "14g", benefits: "Street food craving" },
                { name: "Fried rice + manchurian + spring rolls (2)", calories: 820, protein: "24g", benefits: "Chinese takeout night" },
                { name: "Paratha (2 stuffed) + curd + pickle", calories: 640, protein: "16g", benefits: "Comfort food day" },
                { name: "Ice cream (2 scoops) + brownie", calories: 580, protein: "8g", benefits: "Dessert celebration" }
            ]
        };

        const dailyTargets = {
            vikas: { calories: 1800, protein: 140, carbs: 180, fats: 60, water: 3.5 },
            supriya: { calories: 1500, protein: 100, carbs: 150, fats: 50, water: 3 }
        };

        // LocalStorage wrapper
        const storage = {
            get: (key) => {
                const data = localStorage.getItem(key);
                return data ? { value: data } : null;
            },
            set: (key, value) => {
                localStorage.setItem(key, value);
                return { key, value };
            }
        };

        function DietTracker() {
            const [currentUser, setCurrentUser] = useState('vikas');
            const [currentView, setCurrentView] = useState('today');
            const [selectedMeals, setSelectedMeals] = useState({});
            const [checkedMeals, setCheckedMeals] = useState({});
            const [expandedSection, setExpandedSection] = useState(null);
            const [waterIntake, setWaterIntake] = useState(0);
            const [exerciseMinutes, setExerciseMinutes] = useState(0);
            const [notes, setNotes] = useState('');
            const [dailyWeight, setDailyWeight] = useState('');
            const [isCheatDay, setIsCheatDay] = useState(false);
            const [cheatMeal, setCheatMeal] = useState(null);
            const [weightHistory, setWeightHistory] = useState([]);
            const [goalWeights] = useState({ vikas: 80, supriya: 55 });

            const today = new Date().toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });

            useEffect(() => {
                loadData();
                loadWeightHistory();
            }, [currentUser]);

            const loadData = () => {
                try {
                    const dateKey = new Date().toISOString().split('T')[0];
                    const storageKey = `diet-${currentUser}-${dateKey}`;
                    const result = storage.get(storageKey);
                    
                    if (result) {
                        const data = JSON.parse(result.value);
                        setSelectedMeals(data.selectedMeals || {});
                        setCheckedMeals(data.checkedMeals || {});
                        setWaterIntake(data.waterIntake || 0);
                        setExerciseMinutes(data.exerciseMinutes || 0);
                        setNotes(data.notes || '');
                        setDailyWeight(data.dailyWeight || '');
                        setIsCheatDay(data.isCheatDay || false);
                        setCheatMeal(data.cheatMeal || null);
                    }
                } catch (error) {
                    console.log('No data for today');
                }
            };

            const loadWeightHistory = () => {
                try {
                    const historyKey = `weight-history-${currentUser}`;
                    const result = storage.get(historyKey);
                    
                    if (result) {
                        setWeightHistory(JSON.parse(result.value));
                    } else {
                        setWeightHistory([]);
                    }
                } catch (error) {
                    console.log('No weight history');
                    setWeightHistory([]);
                }
            };

            const saveData = () => {
                try {
                    const dateKey = new Date().toISOString().split('T')[0];
                    const storageKey = `diet-${currentUser}-${dateKey}`;
                    const data = {
                        selectedMeals,
                        checkedMeals,
                        waterIntake,
                        exerciseMinutes,
                        notes,
                        dailyWeight,
                        isCheatDay,
                        cheatMeal,
                        timestamp: new Date().toISOString()
                    };
                    storage.set(storageKey, JSON.stringify(data));
                } catch (error) {
                    console.error('Save failed:', error);
                }
            };

            const saveWeightEntry = () => {
                if (!dailyWeight) {
                    alert('⚠️ Please enter your weight first!');
                    return;
                }
                
                try {
                    const dateKey = new Date().toISOString().split('T')[0];
                    const newEntry = {
                        date: dateKey,
                        weight: parseFloat(dailyWeight),
                        timestamp: new Date().toISOString()
                    };

                    const updatedHistory = [...weightHistory.filter(e => e.date !== dateKey), newEntry]
                        .sort((a, b) => new Date(b.date) - new Date(a.date))
                        .slice(0, 90);

                    const historyKey = `weight-history-${currentUser}`;
                    storage.set(historyKey, JSON.stringify(updatedHistory));
                    setWeightHistory(updatedHistory);
                    
                    alert('✅ Weight saved successfully!');
                } catch (error) {
                    console.error('Weight save failed:', error);
                    alert('❌ Failed to save weight. Please try again.');
                }
            };

            useEffect(() => {
                saveData();
            }, [selectedMeals, checkedMeals, waterIntake, exerciseMinutes, notes, dailyWeight, isCheatDay, cheatMeal]);

            const selectMeal = (category, meal) => {
                setSelectedMeals(prev => ({ ...prev, [category]: meal }));
                setExpandedSection(null);
            };

            const toggleMealCheck = (category) => {
                setCheckedMeals(prev => ({ ...prev, [category]: !prev[category] }));
            };

            const calculateTotals = () => {
                let totalCalories = 0;
                let totalProtein = 0;

                Object.entries(selectedMeals).forEach(([category, meal]) => {
                    if (meal && checkedMeals[category]) {
                        totalCalories += meal.calories;
                        if (meal.protein) {
                            totalProtein += parseInt(meal.protein);
                        }
                    }
                });

                if (isCheatDay && cheatMeal && checkedMeals['cheatMeal']) {
                    totalCalories += cheatMeal.calories;
                    if (cheatMeal.protein) {
                        totalProtein += parseInt(cheatMeal.protein);
                    }
                }

                return { totalCalories, totalProtein };
            };

            const getWeeklyProgress = () => {
                const lastWeek = weightHistory.slice(0, 7);
                if (lastWeek.length < 2) return null;
                
                const startWeight = lastWeek[lastWeek.length - 1].weight;
                const endWeight = lastWeek[0].weight;
                return (startWeight - endWeight).toFixed(1);
            };

            const getMonthlyProgress = () => {
                const lastMonth = weightHistory.slice(0, 30);
                if (lastMonth.length < 2) return null;
                
                const startWeight = lastMonth[lastMonth.length - 1].weight;
                const endWeight = lastMonth[0].weight;
                return (startWeight - endWeight).toFixed(1);
            };

            const { totalCalories, totalProtein } = calculateTotals();
            const targets = dailyTargets[currentUser];
            const calorieProgress = (totalCalories / targets.calories) * 100;
            const proteinProgress = (totalProtein / targets.protein) * 100;
            
            const mealCategories = [
                { key: 'earlyMorning', name: 'Early Morning', time: '7:30 AM', icon: '🌅' },
                { key: 'breakfast', name: 'Breakfast', time: '8:30 AM', icon: '🍳' },
                { key: 'midMorningSnack', name: 'Mid-Morning', time: '11:00 AM', icon: '🥗' },
                { key: 'lunch', name: 'Lunch', time: '12:30 PM', icon: '🍱' },
                { key: 'afternoonSnack', name: 'Afternoon', time: '4:00 PM', icon: '🥜' },
                { key: 'dinner', name: 'Dinner', time: '7:00 PM', icon: '🍽️' }
            ];

            const waterGlasses = 10;
            const caloriesBurned = exerciseMinutes * 7;

            const currentWeight = weightHistory.length > 0 ? weightHistory[0].weight : (currentUser === 'vikas' ? 93 : 60);
            const goalWeight = goalWeights[currentUser];
            const weightToLose = currentWeight && goalWeight ? currentWeight - goalWeight : 0;
            const weeklyProgress = getWeeklyProgress();
            const monthlyProgress = getMonthlyProgress();

            return (
                <div className="min-h-screen bg-gradient-to-br from-green-50 via-blue-50 to-purple-50 p-3 md:p-6">
                    <div className="max-w-6xl mx-auto">
                        {/* Header */}
                        <div className="bg-white rounded-2xl shadow-xl p-4 md:p-6 mb-4">
                            <div className="flex items-center justify-between mb-4">
                                <div>
                                    <h1 className="text-2xl md:text-3xl font-bold text-gray-800">Smart Diet Tracker</h1>
                                    <p className="text-sm text-gray-600 mt-1">{today}</p>
                                </div>
                                <TrendingDown className="w-10 h-10 md:w-12 md:h-12 text-green-600" />
                            </div>

                            {/* User Toggle */}
                            <div className="grid grid-cols-2 gap-3 mb-4">
                                <button
                                    onClick={() => setCurrentUser('vikas')}
                                    className={`py-3 px-4 rounded-xl font-semibold transition-all ${
                                        currentUser === 'vikas'
                                            ? 'bg-gradient-to-r from-blue-600 to-blue-700 text-white shadow-lg'
                                            : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
                                    }`}
                                >
                                    <User className="inline w-5 h-5 mr-2" />
                                    <span className="text-sm md:text-base">Vikas</span>
                                </button>
                                <button
                                    onClick={() => setCurrentUser('supriya')}
                                    className={`py-3 px-4 rounded-xl font-semibold transition-all ${
                                        currentUser === 'supriya'
                                            ? 'bg-gradient-to-r from-pink-600 to-pink-700 text-white shadow-lg'
                                            : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
                                    }`}
                                >
                                    <User className="inline w-5 h-5 mr-2" />
                                    <span className="text-sm md:text-base">Supriya</span>
                                </button>
                            </div>

                            {/* View Toggle */}
                            <div className="grid grid-cols-3 gap-2">
                                <button
                                    onClick={() => setCurrentView('today')}
                                    className={`py-2 px-3 rounded-lg font-medium text-sm transition-all ${
                                        currentView === 'today'
                                            ? 'bg-green-600 text-white shadow-md'
                                            : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
                                    }`}
                                >
                                    Today
                                </button>
                                <button
                                    onClick={() => setCurrentView('weekly')}
                                    className={`py-2 px-3 rounded-lg font-medium text-sm transition-all ${
                                        currentView === 'weekly'
                                            ? 'bg-blue-600 text-white shadow-md'
                                            : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
                                    }`}
                                >
                                    Weekly
                                </button>
                                <button
                                    onClick={() => setCurrentView('monthly')}
                                    className={`py-2 px-3 rounded-lg font-medium text-sm transition-all ${
                                        currentView === 'monthly'
                                            ? 'bg-purple-600 text-white shadow-md'
                                            : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
                                    }`}
                                >
                                    Monthly
                                </button>
                            </div>
                        </div>

                        {/* TODAY VIEW */}
                        {currentView === 'today' && (
                            <>
                                {/* Daily Weight Entry */}
                                <div className="bg-gradient-to-r from-blue-500 to-purple-500 rounded-2xl shadow-xl p-4 md:p-6 mb-4 text-white">
                                    <div className="flex items-center justify-between mb-3">
                                        <h3 className="text-xl font-bold flex items-center">
                                            <Target className="w-6 h-6 mr-2" />
                                            Today's Weight Entry
                                        </h3>
                                    </div>
                                    <div className="flex gap-3 items-end">
                                        <div className="flex-1">
                                            <label className="block text-sm mb-2 opacity-90">Enter your weight today:</label>
                                            <input
                                                type="number"
                                                value={dailyWeight}
                                                onChange={(e) => setDailyWeight(e.target.value)}
                                                className="w-full px-4 py-3 rounded-lg text-gray-800 font-semibold text-lg focus:outline-none focus:ring-2 focus:ring-white"
                                                placeholder={currentWeight ? currentWeight.toString() : "Enter weight"}
                                                step="0.1"
                                            />
                                        </div>
                                        <button
                                            onClick={saveWeightEntry}
                                            className="px-6 py-3 bg-white text-purple-600 font-bold rounded-lg hover:bg-opacity-90 transition-all"
                                        >
                                            Save
                                        </button>
                                    </div>
                                    {currentWeight && goalWeight && (
                                        <div className="mt-3 text-sm opacity-90">
                                            Current: {currentWeight}kg • Goal: {goalWeight}kg • To Lose: {weightToLose.toFixed(1)}kg
                                        </div>
                                    )}
                                </div>

                                {/* Cheat Day Toggle */}
                                <div className="bg-gradient-to-r from-orange-400 to-red-400 rounded-2xl shadow-xl p-4 md:p-6 mb-4">
                                    <div className="flex items-center justify-between">
                                        <div className="flex items-center gap-3">
                                            <Pizza className="w-8 h-8 text-white" />
                                            <div className="text-white">
                                                <h3 className="text-xl font-bold">Cheat Day Mode</h3>
                                                <p className="text-sm opacity-90">You deserve a break! Track your treat meal</p>
                                            </div>
                                        </div>
                                        <button
                                            onClick={() => setIsCheatDay(!isCheatDay)}
                                            className={`px-6 py-3 rounded-xl font-bold transition-all ${
                                                isCheatDay 
                                                    ? 'bg-white text-red-600' 
                                                    : 'bg-white bg-opacity-30 text-white hover:bg-opacity-50'
                                            }`}
                                        >
                                            {isCheatDay ? '✅ Active' : 'Activate'}
                                        </button>
                                    </div>

                                    {isCheatDay && (
                                        <div className="mt-4 bg-white rounded-xl p-4">
                                            <h4 className="font-bold text-gray-800 mb-3">Select Your Cheat Meal:</h4>
                                            <div className="space-y-2 max-h-64 overflow-y-auto">
                                                {mealDatabase.cheatMeals.map((meal, idx) => (
                                                    <button
                                                        key={idx}
                                                        onClick={() => {
                                                            setCheatMeal(meal);
                                                            setCheckedMeals(prev => ({ ...prev, cheatMeal: true }));
                                                        }}
                                                        className={`w-full text-left p-3 rounded-lg border-2 transition-all ${
                                                            cheatMeal?.name === meal.name
                                                                ? 'border-red-500 bg-red-50'
                                                                : 'border-gray-200 hover:border-gray-300'
                                                        }`}
                                                    >
                                                        <div className="flex justify-between items-center">
                                                            <span className="font-semibold text-gray-800">{meal.name}</span>
                                                            <span className="text-red-600 font-bold">{meal.calories} cal</span>
                                                        </div>
                                                        <div className="text-xs text-gray-600 mt-1">{meal.benefits}</div>
                                                    </button>
                                                ))}
                                            </div>
                                            {cheatMeal && (
                                                <div className="mt-3 p-3 bg-yellow-50 rounded-lg border-2 border-yellow-300">
                                                    <div className="flex items-center gap-2">
                                                        <input
                                                            type="checkbox"
                                                            checked={checkedMeals['cheatMeal'] || false}
                                                            onChange={() => toggleMealCheck('cheatMeal')}
                                                            className="w-5 h-5"
                                                        />
                                                        <span className="text-sm font-semibold text-gray-700">
                                                            I've enjoyed my {cheatMeal.name} (+{cheatMeal.calories} calories)
                                                        </span>
                                                    </div>
                                                </div>
                                            )}
                                        </div>
                                    )}
                                </div>

                                {/* Daily Targets Dashboard */}
                                <div className="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4 mb-4">
                                    <div className="bg-white rounded-xl shadow-md p-4">
                                        <div className="flex items-center justify-between mb-2">
                                            <Flame className="w-5 h-5 text-orange-600" />
                                            <span className="text-xs text-gray-500">Calories</span>
                                        </div>
                                        <div className="text-xl md:text-2xl font-bold text-gray-800">{totalCalories}</div>
                                        <div className="text-xs text-gray-600">of {targets.calories}</div>
                                        <div className="w-full bg-gray-200 rounded-full h-2 mt-2">
                                            <div
                                                className="bg-orange-600 h-2 rounded-full transition-all"
                                                style={{ width: `${Math.min(calorieProgress, 100)}%` }}
                                            />
                                        </div>
                                    </div>

                                    <div className="bg-white rounded-xl shadow-md p-4">
                                        <div className="flex items-center justify-between mb-2">
                                            <Utensils className="w-5 h-5 text-purple-600" />
                                            <span className="text-xs text-gray-500">Protein</span>
                                        </div>
                                        <div className="text-xl md:text-2xl font-bold text-gray-800">{totalProtein}g</div>
                                        <div className="text-xs text-gray-600">of {targets.protein}g</div>
                                        <div className="w-full bg-gray-200 rounded-full h-2 mt-2">
                                            <div
                                                className="bg-purple-600 h-2 rounded-full transition-all"
                                                style={{ width: `${Math.min(proteinProgress, 100)}%` }}
                                            />
                                        </div>
                                    </div>

                                    <div className="bg-white rounded-xl shadow-md p-4">
                                        <div className="flex items-center justify-between mb-2">
                                            <Droplet className="w-5 h-5 text-blue-600" />
                                            <span className="text-xs text-gray-500">Water</span>
                                        </div>
                                        <div className="text-xl md:text-2xl font-bold text-gray-800">{waterIntake}</div>
                                        <div className="text-xs text-gray-600">of {waterGlasses} glasses</div>
                                        <div className="flex gap-1 mt-2">
                                            {[...Array(Math.min(waterGlasses, 10))].map((_, i) => (
                                                <button
                                                    key={i}
                                                    onClick={() => setWaterIntake(i < waterIntake ? i : i + 1)}
                                                    className={`flex-1 h-6 rounded transition-all ${
                                                        i < waterIntake ? 'bg-blue-600' : 'bg-gray-200 hover:bg-gray-300'
                                                    }`}
                                                />
                                            ))}
                                        </div>
                                    </div>

                                    <div className="bg-white rounded-xl shadow-md p-4">
                                        <div className="flex items-center justify-between mb-2">
                                            <Activity className="w-5 h-5 text-green-600" />
                                            <span className="text-xs text-gray-500">Exercise</span>
                                        </div>
                                        <div className="text-xl md:text-2xl font-bold text-gray-800">{exerciseMinutes}</div>
                                        <div className="text-xs text-gray-600">minutes</div>
                                        <input
                                            type="range"
                                            min="0"
                                            max="90"
                                            value={exerciseMinutes}
                                            onChange={(e) => setExerciseMinutes(parseInt(e.target.value))}
                                            className="w-full mt-2"
                                        />
                                        <div className="text-xs text-green-600 mt-1">~{caloriesBurned} cal burned</div>
                                    </div>
                                </div>

                                {/* Meal Selection */}
                                <div className="bg-white rounded-2xl shadow-xl p-4 md:p-6 mb-4">
                                    <h2 className="text-xl md:text-2xl font-bold text-gray-800 mb-4 flex items-center">
                                        <Calendar className="w-6 h-6 mr-2 text-green-600" />
                                        Today's Meals
                                    </h2>

                                    <div className="space-y-3">
                                        {mealCategories.map((category) => {
                                            const selectedMeal = selectedMeals[category.key];
                                            const isChecked = checkedMeals[category.key];
                                            const isExpanded = expandedSection === category.key;

                                            return (
                                                <div key={category.key} className="border-2 border-gray-200 rounded-xl overflow-hidden">
                                                    <div className={`p-4 ${isChecked ? 'bg-green-50' : 'bg-gray-50'}`}>
                                                        <div className="flex items-center justify-between">
                                                            <div className="flex items-center gap-3 flex-1">
                                                                <button
                                                                    onClick={() => selectedMeal && toggleMealCheck(category.key)}
                                                                    disabled={!selectedMeal}
                                                                    className="focus:outline-none"
                                                                >
                                                                    {isChecked ? (
                                                                        <CheckCircle2 className="w-6 h-6 text-green-600" />
                                                                    ) : (
                                                                        <Circle className="w-6 h-6 text-gray-400" />
                                                                    )}
                                                                </button>
                                                                <div className="flex-1">
                                                                    <div className="flex items-center gap-2 mb-1">
                                                                        <span className="text-xl">{category.icon}</span>
                                                                        <span className="font-bold text-gray-800 text-sm md:text-base">{category.name}</span>
                                                                        <span className="text-xs text-gray-500">{category.time}</span>
                                                                    </div>
                                                                    {selectedMeal ? (
                                                                        <div className="text-sm">
                                                                            <span className="text-gray-700">{selectedMeal.name}</span>
                                                                            <span className="mx-2 text-gray-400">•</span>
                                                                            <span className="text-orange-600 font-semibold">{selectedMeal.calories} cal</span>
                                                                            {selectedMeal.protein && (
                                                                                <>
                                                                                    <span className="mx-2 text-gray-400">•</span>
                                                                                    <span className="text-purple-600 font-semibold">{selectedMeal.protein}</span>
                                                                                </>
                                                                            )}
                                                                        </div>
                                                                    ) : (
                                                                        <span className="text-sm text-gray-500">Tap to select meal</span>
                                                                    )}
                                                                </div>
                                                            </div>
                                                            <button
                                                                onClick={() => setExpandedSection(isExpanded ? null : category.key)}
                                                                className="ml-2 text-gray-600 hover:text-gray-800"
                                                            >
                                                                {isExpanded ? <ChevronUp className="w-5 h-5" /> : <ChevronDown className="w-5 h-5" />}
                                                            </button>
                                                        </div>
                                                    </div>

                                                    {isExpanded && (
                                                        <div className="p-4 bg-white max-h-96 overflow-y-auto">
                                                            <div className="space-y-2">
                                                                {mealDatabase[category.key].map((meal, idx) => (
                                                                    <button
                                                                        key={idx}
                                                                        onClick={() => selectMeal(category.key, meal)}
                                                                        className={`w-full text-left p-3 rounded-lg border-2 transition-all ${
                                                                            selectedMeal?.name === meal.name
                                                                                ? 'border-green-500 bg-green-50'
                                                                                : 'border-gray-200 hover:border-gray-300 hover:bg-gray-50'
                                                                        }`}
                                                                    >
                                                                        <div className="flex justify-between items-start mb-1">
                                                                            <span className="font-semibold text-gray-800 text-sm">{meal.name}</span>
                                                                            <span className="text-orange-600 font-bold text-sm">{meal.calories} cal</span>
                                                                        </div>
                                                                        {meal.protein && (
                                                                            <div className="text-xs text-purple-600 mb-1">Protein: {meal.protein}</div>
                                                                        )}
                                                                        <div className="text-xs text-gray-600 italic">{meal.benefits}</div>
                                                                    </button>
                                                                ))}
                                                            </div>
                                                        </div>
                                                    )}
                                                </div>
                                            );
                                        })}
                                    </div>
                                </div>

                                {/* Net Calories */}
                                <div className="bg-gradient-to-r from-orange-500 to-red-500 rounded-2xl shadow-xl p-6 mb-6 text-white">
                                    <h3 className="text-xl font-bold mb-3 flex items-center">
                                        <Flame className="w-6 h-6 mr-2" />
                                        Net Calorie Balance
                                    </h3>
                                    <div className="grid grid-cols-3 gap-4 text-center">
                                        <div>
                                            <div className="text-2xl font-bold">{totalCalories}</div>
                                            <div className="text-sm opacity-90">Consumed</div>
                                        </div>
                                        <div>
                                            <div className="text-2xl font-bold">-{caloriesBurned}</div>
                                            <div className="text-sm opacity-90">Burned</div>
                                        </div>
                                        <div className="border-l-2 border-white border-opacity-30">
                                            <div className="text-3xl font-bold">{totalCalories - caloriesBurned}</div>
                                            <div className="text-sm opacity-90">Net</div>
                                        </div>
                                    </div>
                                    {isCheatDay && (
                                        <div className="mt-4 text-sm opacity-90 bg-white bg-opacity-20 p-3 rounded-lg">
                                            🎉 It's your cheat day! Enjoy your meal and get back on track tomorrow!
                                        </div>
                                    )}
                                </div>

                                {/* Notes */}
                                <div className="bg-white rounded-2xl shadow-lg p-6">
                                    <h3 className="text-xl font-bold text-gray-800 mb-3">📝 Daily Notes</h3>
                                    <textarea
                                        value={notes}
                                        onChange={(e) => setNotes(e.target.value)}
                                        placeholder="How do you feel? Energy levels? Hunger? Cravings?"
                                        className="w-full p-3 border-2 border-gray-200 rounded-xl focus:border-green-500 focus:outline-none text-sm"
                                        rows="4"
                                    />
                                </div>
                            </>
                        )}

                        {/* WEEKLY VIEW */}
                        {currentView === 'weekly' && (
                            <div className="space-y-6">
                                <div className="bg-white rounded-2xl shadow-xl p-6">
                                    <h2 className="text-2xl font-bold text-gray-800 mb-4 flex items-center">
                                        <BarChart3 className="w-6 h-6 mr-2 text-blue-600" />
                                        Weekly Progress
                                    </h2>

                                    {weeklyProgress && (
                                        <div className="bg-gradient-to-r from-green-500 to-teal-500 rounded-xl p-6 mb-6 text-white">
                                            <div className="text-center">
                                                <div className="text-5xl font-bold mb-2">
                                                    {weeklyProgress > 0 ? '-' : '+'}{Math.abs(weeklyProgress)} kg
                                                </div>
                                                <div className="text-xl opacity-90">This Week's Change</div>
                                                {weeklyProgress > 0 && (
                                                    <div className="mt-3 text-sm">
                                                        🎉 Great job! Keep up the consistency!
                                                    </div>
                                                )}
                                            </div>
                                        </div>
                                    )}

                                    {weightHistory.length > 0 ? (
                                        <div className="space-y-3">
                                            {weightHistory.slice(0, 7).map((entry, idx) => {
                                                const date = new Date(entry.date);
                                                const dayName = date.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' });
                                                const prevWeight = idx < weightHistory.length - 1 ? weightHistory[idx + 1].weight : entry.weight;
                                                const change = prevWeight - entry.weight;

                                                return (
                                                    <div key={entry.date} className="flex items-center justify-between p-4 bg-gray-50 rounded-xl">
                                                        <div className="flex items-center gap-3">
                                                            <div className="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center">
                                                                <span className="font-bold text-blue-600">{date.getDate()}</span>
                                                            </div>
                                                            <div>
                                                                <div className="font-semibold text-gray-800">{dayName}</div>
                                                                <div className="text-sm text-gray-600">{entry.weight} kg</div>
                                                            </div>
                                                        </div>
                                                        {idx < weightHistory.length - 1 && change !== 0 && (
                                                            <div className={`font-bold ${change > 0 ? 'text-green-600' : 'text-red-600'}`}>
                                                                {change > 0 ? '-' : '+'}{Math.abs(change).toFixed(1)} kg
                                                            </div>
                                                        )}
                                                    </div>
                                                );
                                            })}
                                        </div>
                                    ) : (
                                        <div className="text-center py-12 text-gray-500">
                                            <Calendar className="w-16 h-16 mx-auto mb-4 opacity-50" />
                                            <p>Start logging your weight daily to see weekly progress!</p>
                                        </div>
                                    )}
                                </div>
                            </div>
                        )}

                        {/* MONTHLY VIEW */}
                        {currentView === 'monthly' && (
                            <div className="space-y-6">
                                <div className="bg-white rounded-2xl shadow-xl p-6">
                                    <h2 className="text-2xl font-bold text-gray-800 mb-4 flex items-center">
                                        <Trophy className="w-6 h-6 mr-2 text-yellow-600" />
                                        Monthly Progress
                                    </h2>

                                    {monthlyProgress && (
                                        <div className="bg-gradient-to-r from-purple-500 to-pink-500 rounded-xl p-6 mb-6 text-white">
                                            <div className="text-center">
                                                <div className="text-5xl font-bold mb-2">
                                                    {monthlyProgress > 0 ? '-' : '+'}{Math.abs(monthlyProgress)} kg
                                                </div>
                                                <div className="text-xl opacity-90">This Month's Change</div>
                                                {monthlyProgress > 0 && (
                                                    <div className="mt-3 text-sm">
                                                        🏆 Incredible progress! You're crushing your goals!
                                                    </div>
                                                )}
                                            </div>
                                        </div>
                                    )}

                                    {weightHistory.length >= 7 && (
                                        <div className="bg-gradient-to-r from-yellow-400 to-orange-500 rounded-2xl shadow-xl p-6 text-gray-900 mb-6">
                                            <h3 className="text-xl font-bold mb-4">🎯 Achievement Stats</h3>
                                            <div className="grid grid-cols-2 gap-4">
                                                <div className="bg-white bg-opacity-80 rounded-xl p-4 text-center">
                                                    <div className="text-3xl font-bold">{weightHistory.length}</div>
                                                    <div className="text-sm">Days Logged</div>
                                                </div>
                                                <div className="bg-white bg-opacity-80 rounded-xl p-4 text-center">
                                                    <div className="text-3xl font-bold">{Math.floor(weightHistory.length / 7)}</div>
                                                    <div className="text-sm">Weeks Tracked</div>
                                                </div>
                                                <div className="bg-white bg-opacity-80 rounded-xl p-4 text-center">
                                                    <div className="text-3xl font-bold">
                                                        {currentWeight && goalWeight ? ((1 - (weightToLose / (currentWeight))) * 100).toFixed(0) : '0'}%
                                                    </div>
                                                    <div className="text-sm">Progress Made</div>
                                                </div>
                                                <div className="bg-white bg-opacity-80 rounded-xl p-4 text-center">
                                                    <div className="text-3xl font-bold">
                                                        {currentWeight && goalWeight ? Math.ceil(weightToLose / 0.75) : '?'}
                                                    </div>
                                                    <div className="text-sm">Weeks to Goal</div>
                                                </div>
                                            </div>
                                        </div>
                                    )}

                                    {weightHistory.length === 0 && (
                                        <div className="text-center py-12 text-gray-500">
                                            <Trophy className="w-16 h-16 mx-auto mb-4 opacity-50" />
                                            <p>Keep logging to see your monthly trends!</p>
                                        </div>
                                    )}
                                </div>
                            </div>
                        )}

                        {/* Motivation Footer */}
                        <div className="bg-gradient-to-r from-green-600 to-teal-600 rounded-2xl shadow-xl p-6 mt-6 text-white text-center">
                            <h3 className="text-2xl font-bold mb-2">💪 Keep Going, {currentUser === 'vikas' ? 'Vikas' : 'Supriya'}!</h3>
                            <p className="text-lg opacity-90">
                                Consistency beats perfection. Every healthy choice matters!
                            </p>
                        </div>
                    </div>
                </div>
            );
        }

        ReactDOM.render(<DietTracker />, document.getElementById('root'));
    </script>
</body>
</html>
