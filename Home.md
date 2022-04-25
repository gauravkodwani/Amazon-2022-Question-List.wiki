## Q1

    Given the stock prices of n months, the net price change for the i-th month is defined as the absolute difference between the average of stock prices for the first i months and for the remaining (n−i) months where 1≤i≤n.
    Note that these averages are rounded down to an integer.

    The average of a set of integers here is defined as the sum of integers divided by the number of integers, rounded down to the nearest integer.
    For example, the average of [1, 2, 3, 4] is the floor of (1 + 2 + 3 + 4) / 4 = 2.5 and the floor of 2.5 is 2.

    Given an array of stock prices, find the month at which the net price change is minimum.
    If there are several such months, return the earliest month.


### Solution

   
      def findEarliestMonth(stockPrice):
        month = 0
        change = max(stockPrice)
        l = []
        total_sum = sum(stockPrice)
        left = 0
        left_sum = 0
        while (len(stockPrice) > 1):
            left = stockPrice.pop(0)
            l.append(left)
            left_sum += left
            avg1 = left_sum // len(l)
            avg2 = (total_sum - left_sum) // len(stockPrice)
            print(avg1, avg2)
            if (abs(avg1 - avg2) < change):
                change = abs(avg1 - avg2)
                month = len(l)
        return month

### My Solution

    def findEarliestMonth(stockPrices):
        month = 0
        change = max(stockPrices)
        rightSum = leftSum = 0
        for stockPrice in stockPrices:
            rightSum += stockPrice
        leftCount = 0
        rightCount = len(stockPrices)
        
        for i in range(len(stockPrices) - 1):
            leftCount += 1
            leftSum += stockPrices[i]
            rightCount -= 1
            rightSum -= stockPrices[i]
            
            leftAvg = leftSum // leftCount
            rightAvg = rightSum // rightCount
            
            if change > abs(leftAvg - rightAvg):
                month = i + 1
                change = abs(leftAvg - rightAvg)
            
        return month

***

## Q2 
    1. Min cost to join ropes of given lengths (https://www.geeksforgeeks.org/connect-n-ropes-minimum-cost/)
    2. Similar to BFS in a matrix.

## NO - Solution

### My Solution
    
    import heapq
    
    def minCost(arr):
        heapq.heapify(arr)
        result = 0
        
        while(len(arr) > 1):
            
            # Extract shortest two ropes from arr
            first = heapq.heappop(arr)
            second = heapq.heappop(arr)
            
            #Connect the ropes: update result
            # and insert the new rope to arr
            result += first + second
            heapq.heappush(arr, first + second)
            
        return result
***

## Q3
    Given an array of points where points[i] = [xi, yi] represents a point on the X-Y plane and an integer k, return the k closest points to the origin (0, 0).
    The distance between two points on the X-Y plane is the Euclidean distance (i.e., √(x1 - x2)2 + (y1 - y2)2).
    You may return the answer in any order. The answer is guaranteed to be unique (except for the order that it is in).

![image](https://user-images.githubusercontent.com/25654651/164752150-8f2d8823-b7f6-4a17-95a4-2f430c59189b.png)

### Example 1:
    Input: points = [[1,3],[-2,2]], k = 1
    Output: [[-2,2]]
    Explanation:
    The distance between (1, 3) and the origin is sqrt(10).
    The distance between (-2, 2) and the origin is sqrt(8).
    Since sqrt(8) < sqrt(10), (-2, 2) is closer to the origin.
    We only want the closest k = 1 points from the origin, so the answer is just [[-2,2]].

### Example 2:
    Input: points = [[3,3],[5,-1],[-2,4]], k = 2
    Output: [[3,3],[-2,4]]
    Explanation: The answer [[-2,4],[3,3]] would also be accepted.

### Solution

    class Solution {
    public:
        vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
            priority_queue<pair<int, int>> maxPQ;
            for (int i = 0 ; i < points.size(); i++) {
                pair<int, int> entry = {squaredDistance(points[i]), i};
                if (maxPQ.size() < k) {
                    // Fill the max PQ up to k points
                    maxPQ.push(entry);
                } else if (entry.first < maxPQ.top().first) {
                    // If the max PQ is full and a closer point is found,
                    // discard the farthest point and add this one
                    maxPQ.pop();
                    maxPQ.push(entry);
                }
            }
            
            // Return all points stored in the max PQ
            vector<vector<int>> answer;
            while (!maxPQ.empty()) {
                int entryIndex = maxPQ.top().second;
                maxPQ.pop();
                answer.push_back(points[entryIndex]);
            }
            return answer;
        }

    private:
        int squaredDistance(vector<int>& point) {
            // Calculate and return the squared Euclidean distance
            return point[0] * point[0] + point[1] * point[1];
        }
    };

### My Solution

    https://leetcode.com/problems/k-closest-points-to-origin/solution/


***

## Q4

    Amazon Alexa AI team is working to add feature that suggest days for camping based on the weather forecast. 
    According to survey, a day is ideal for camping if the amount of rainfall has been non-increasing for the 
    prior k days from the considered day and will be non-decreasing for the following k days from the considered day. 
    Given the predicted rainfall for the next n days, find all ideal days. Formally a day is ideal if the following is
    true. day[i-k]>=day[i-k+1]>=....>=day[i-1]>=day[i]<=day[i+1]<=....<=day[i+k-1]<=day[i+k]

    Return the ideal days in ascending order. The ith element of the array represents the data for the day i+1. 
    Example, given/Input day=[3,2,2,2,3,4], k=2 here day1>=day2>=day3<=day4<=day5, so day3 is ideal
    also day2>=day3>=day4<=day5<=day6, so day4 is ideal The answer is [3,4]

    Ex:- Given/Input day=[1,0,1,0,1], k=1
    So, day1>=day2<=day3
    day3>=day4<=day5
    Output: [2,4]

    

    Ex:- Given/input day=[1,0,0,0,1], k=2
    So, day1>=day2>=day3 <=day4<=day5
    Output: [3]

    

    Ex:- Given day=[1,1,1,1,1,1,1,1,1,1], k=3

    

    So, day1>=day2>=day3>=day4<=day5<=day6<=day7
    day2>=day3>=day4>=day5<=day6<=day7<=day8
    day3>=day4>=day5>=day6<=day7<=day8<=day9
    day4>=day5>=day6>=day7<=day8<=day9<=day10
    Output: [4,5,6,7]

    

    Input method takes 2 arguments day[n] and k(an integer)
    returns int[], the ideal days in sorted ascending


### Solution


    def idealDays(days, k):
        n = len(days)
        result = []
        leftIdeal = [0 for _ in range(n)]
        rightIdeal = [0 for _ in range(n)]
        for i in range(1, n):
            if days[i] <= days[i-1]:
                leftIdeal[i] = leftIdeal[i-1] + 1
        for i in reversed(range(n-1)):
            if days[i] <= days[i+1]:
                rightIdeal[i] = rightIdeal[i+1] + 1
        for i in range(n):
            if leftIdeal[i] >= k and rightIdeal[i] >= k:
                result.append(i+1)
        return result

***


## Q5

![image](https://user-images.githubusercontent.com/25654651/164773937-ac6d8b22-8928-4d23-b44c-350024155d06.png)

    Amazon warehouse has a group of n items of various wirghts lined up in a row. A segment of contiguously 
    placed items can be shipped ogether if only if the difference betweeen the weihts of the heaviest and 
    lightest item differs by at most k to avoid load imbalance.  

    Given the weights of the n items and an integer k, fine the number of segments of items that can be shipped together.  

    Note: A segment (l,r) is a subarray starting at index l and ending at index r where l less than equal(<=) r.

    Example
    k=3
    weights = [1, 3, 6]

    weight difference between max and min for each (l,r) index pair are:


    (0,0) -> max(weights[0]) - min(weights[0]) = max(1)-min(1) = 1-1 =0
    (0,1) - > max(weights[0],weights[1]) - min(weights[0],weights[1])= max(1,3)-min(1,3)=3-1=2
    (0,2) - > max(weights[0],weights[1],weights[2]) - min(weights[0],weights[1],weights[2])= max(1,3,6)-min(1,3,6)=6-1=5
    (1,1) -> max(weights[1]) - min(weights[1]) = max(3)-min(3) = 3-3 =0
    (1,2) -> max(weights[1],weights[2]) - min(weights[1],weights[2]) = max(3,6)-min(3,6) = 6-3 =3
    (2,2) -> max(weights[2])-min(weights[2]) = max(6)-min(6) = 6-6 =0
    
    as only 5 out 6 pair, is less than equal equal to k (3) , so the number of segemets that can shipped together is 5.


***

## Q6

    Amazon Prime Games is designing a game. The player needs to pass n rounds sequentially in this game. Rules of play are as follows:

    The player loses power[i] health to complete round i.
    The player's health must be greater than 0 at all times.
    The player can choose to use armor in any one round. The armor will prevent damage of min(armor, power[i]).

    Determine the minimum starting health for a player to win the game.   

    Example:
    power = [1, 2, 6, 7]
    armor = 5

    Give the player 12 units of health at the beginning of the game. One of the optimal strategies is to use the armor in the third round and only lose 1 unit instead of 6. The health of the player after each round is:

![image](https://user-images.githubusercontent.com/25654651/164774312-38f7a7c2-cd3d-45e4-bebf-f32166c7d5f4.png)

    Round, health

    12
    12-power[0] =12-1=11
    11 - power[1] = 11-2=9
    9-power[2]+armor=9-6+5=8
    8-power[3] =8-7=1

    No lower starting health will allow a win.

### Solution

    def findMinHealth(power, armor):
        n = len(power)
        ans = 0
        arm = True
        for i in range(n):
            if power[i] > armor and arm == True:
                ans += power[i] - armor
                arm = False
            else:
                ans += power[i]
        if arm == True:
            temp = max(power)
            ans -= temp
            arm = False
        return ans + 1

## Q7 Find the password strength.

    For each substring of the password which contains at least one vowel and one consonant, its strength goes up by 1.
    vowels={'a', 'e', 'i', 'o', 'u'}, and rest of letters are all consonant.
    (Only lower alphabet letters)

### Solution

    **https://leetcode.com/discuss/interview-question/1471459/Amazon-OA**


    password = "thisisbeautiful"
    vowels = {'a', 'e', 'i', 'o', 'u'}
    count = 0

    v_found, c_found = False, False        
    for p in password:
      if p in vowels:
        c_found = True
      else:
        v_found = True
      if v_found and c_found:
        count += 1
        v_found, c_found = False, False
    print(count)

  
## Q8

    John (1) and Jack (2), are friends who construct the wall as per the number of bricks given to them.
    They work turn by turn. John works in the increasing order starting from 1 with an increment of 1. 
    Jack places twice the bricks as John places in previous turn. Goal is to find who placed the last brick 
    and how many bricks will be placed in the end.

    Example 1:
    numberOfBricks: 13
    John & Jack will construct the wall
    John 1
    Total Bricks till now: 1
    Jack 1 * 2
    Total Bricks till now: 3
    John 2
    Total Bricks till now: 5
    Jack 2 * 2
    Total Bricks till now: 9
    John 3
    Total Bricks till now: 12
    Jack 3 * 2
    Total Bricks till now: 18
    Since total bricks to be placed were 13. But lastly sum became 18, hence lastly Jack has to place on 1 more brick. 
    The correct answer in result array is:
    result[0] = 2 // as Jack placed the last brick
    result[1] = 1 // only 1 brick was to be placed in the end

    Example 2:
    numberOfBricks: 10
    John & Jack will construct the wall
    John 1
    Total Bricks till now: 1
    Jack 1 * 2
    Total Bricks till now: 3
    John 2
    Total Bricks till now: 5
    Jack 2 * 2
    Total Bricks till now: 9
    John 3
    Total Bricks till now: 12
    Since total bricks to be placed were 10. But lastly sum became 12, hence lastly John has to place on 1 more brick. 
    The correct answer in result array is:
    result[0] = 1 // as John placed the last brick
    result[1] = 1 // only 1 brick was to be placed in the end"

### Solution

    class solution{
        public int[] bricksAndWinner(int numberOfBricks){
        int[] res = new int[2];
        int x = 1; int john = 1,jack = 2;
        int winner = 1;
        while(numberOfBricks>=0){           
                
                //checking if john has bricks available to use for wall
                if(numberOfBricks>x) {
                    numberOfBricks -= x;//Subtracting the number of bricks used by john at x'th time
                }else{
                    winner = john; //Declaring John as winner because he placed the last brick.
                    break; //as we are satisfied with our results, breaking out of loop.
                }
                
                //checking if jack has bricks available twice of john to use for wall
                if(numberOfBricks>2*x) {
                    numberOfBricks -= 2*x; //Subtracting the number of bricks used by jack at x'th time, the number of bricks used by jack is double of john hence 2 * x.
                }else{
                    winner = jack; //Declaring Jack as winner because he placed the last brick.
                    break; //as we are satisfied with our results, breaking out of loop.
                }
                x++; // incrementing x by 1 in each loop.
            }
            res[0] = winner;
            res[1] = numberOfBricks;
          
            return res;
        }

    ## Time Complexity = O(logN)
    ## Space Complexity = O(1)

***

## Q9
    Write a program to count the number of array elements in the range [L,R] which divides all numbers in the range [L,R].

    Sample testcases
    Input 1
    5
    2 4 8 64 16
    1 4
    Output 1
    1
    Input 2
    6
    4 2 4 2 4 2
    1 6
    Output 2
    3

    Anyone please help me out i was not able to paas all the test cases.

    Code constraints
    0 < = L < = R < = N

    Output format
    Displays the number of elements that divide (with remainder 0) all elements in the range L to R

## Q10

    Find number of possible subarrays from an array , where max and min difference of elements in subarray is less than the given limit.

    input : limit ,array
    output : return count of all possible combinations

## Soltion

    def possibleSubArray(arr, K):
        result = 0;
        for i in range(len(arr)):
            Max = arr[i]
            Min = arr[i]
            for j in range(i, len(arr)):
                p = arr[j]
                Max = max(Max, p);
                Min = min(Min, p);
                if Max - Min <= K:
                    result += 1
            
        # result += j - i;

        return result;

***

## Q11

    You are given a list of songs where the ith song has a duration of time[i] seconds.

    Return the number of pairs of songs for which their total duration in seconds is divisible by 60. Formally, we want the number of indices i, j such that i < j with (time[i] + time[j]) % 60 == 0.


### Example 1:

    Input: time = [30,20,150,100,40]
    Output: 3
    Explanation: Three pairs have a total duration divisible by 60:
    (time[0] = 30, time[2] = 150): total duration 180
    (time[1] = 20, time[3] = 100): total duration 120
    (time[1] = 20, time[4] = 40): total duration 60


### Example 2:

    Input: time = [60,60,60]
    Output: 3
    Explanation: All three pairs have a total duration of 120, which is divisible by 60.

### Solution

    int numPairsDivisibleBy60(vector<int>& time) {
        vector<int> c(60);
        int res = 0;
        for (int t : time) {
            res += c[(600 - t) % 60];
            c[t % 60] += 1;
        }
        return res;
    }

### My Solution
    def numPairsDivisibleBy60(time):
        result = 0
        c = [0 for _ in range(60)]
        for t in time:
            result += c[(60 - t) % 60]
            c[t % 60] += 1
        return result


***

## Q12

    On an infinite plane, a robot initially stands at (0, 0) and faces north. Note that:

    The north direction is the positive direction of the y-axis.
    The south direction is the negative direction of the y-axis.
    The east direction is the positive direction of the x-axis.
    The west direction is the negative direction of the x-axis.
    The robot can receive one of three instructions:

    "G": go straight 1 unit.
    "L": turn 90 degrees to the left (i.e., anti-clockwise direction).
    "R": turn 90 degrees to the right (i.e., clockwise direction).
    The robot performs the instructions given in order, and repeats them forever.

    Return true if and only if there exists a circle in the plane such that the robot never leaves the circle.

### Example 1:
    Input: instructions = "GGLLGG"
    Output: true
    Explanation: The robot is initially at (0, 0) facing the north direction.
    "G": move one step. Position: (0, 1). Direction: North.
    "G": move one step. Position: (0, 2). Direction: North.
    "L": turn 90 degrees anti-clockwise. Position: (0, 2). Direction: West.
    "L": turn 90 degrees anti-clockwise. Position: (0, 2). Direction: South.
    "G": move one step. Position: (0, 1). Direction: South.
    "G": move one step. Position: (0, 0). Direction: South.
    Repeating the instructions, the robot goes into the cycle: (0, 0) --> (0, 1) --> (0, 2) --> (0, 1) --> (0, 0).
    Based on that, we return true.

Example 2:
    Input: instructions = "GG"
    Output: false
    Explanation: The robot is initially at (0, 0) facing the north direction.
    "G": move one step. Position: (0, 1). Direction: North.
    "G": move one step. Position: (0, 2). Direction: North.
    Repeating the instructions, keeps advancing in the north direction and does not go into cycles.
    Based on that, we return false.

### Solution
    bool isRobotBounded(string instructions) {
        int x = 0, y = 0, i = 0;
        vector<vector<int>> d = {{0, 1}, {1, 0}, {0, -1}, { -1, 0}};
        for (char & ins : instructions)
            if (ins == 'R')
                i = (i + 1) % 4;
            else if (ins == 'L')
                i = (i + 3) % 4;
            else
                x += d[i][0], y += d[i][1];
        return x == 0 && y == 0 || i > 0;
    }

### My Solution
    def isRobotBounded(instructions):
        x = y = i = 0
        d = [(0, 1), (1, 0), (0, -1), (-1, 0)]
        for inst in instructions:
            if inst == 'R':
                i = (i + 1) % 4
            elif inst == 'L':
                i = (i + 3) % 4
            else:
                x += d[i][0]
                y += d[i][1]
        return x == 0 and y == 0 or i > 0   

***

## Q13

    You are given nums, an array of positive integers of size 2 * n. You must perform n operations on this array.

    In the ith operation (1-indexed), you will:

    Choose two elements, x and y.
    Receive a score of i * gcd(x, y).
    Remove x and y from nums.
    Return the maximum score you can receive after performing n operations.

    The function gcd(x, y) is the greatest common divisor of x and y.

### Example 1:
    Input: nums = [1,2]
    Output: 1
    Explanation: The optimal choice of operations is:
    (1 * gcd(1, 2)) = 1

### Example 2:
    Input: nums = [3,4,6,8]
    Output: 11
    Explanation: The optimal choice of operations is:
    (1 * gcd(3, 6)) + (2 * gcd(4, 8)) = 3 + 8 = 11

### Example 3:
    Input: nums = [1,2,3,4,5,6]
    Output: 14
    Explanation: The optimal choice of operations is:
    (1 * gcd(1, 5)) + (2 * gcd(2, 4)) + (3 * gcd(3, 6)) = 1 + 4 + 9 = 14

### Solution

    int dp[8][16384] = {};
    int maxScore(vector<int>& n, int i = 1, int mask = 0) {
        if (i > n.size() / 2)
            return 0;
        if (!dp[i][mask])
            for (int j = 0; j < n.size(); ++j)
                for (auto k = j + 1; k < n.size(); ++k) {
                    int new_mask = (1 << j) + (1 << k);
                    if ((mask & new_mask) == 0)
                        dp[i][mask] = max(dp[i][mask], i * __gcd(n[j], n[k]) + maxScore(n, i + 1, mask + new_mask));
                }
        return dp[i][mask];
    }

***

## Q14

    A customer wants to buy a pair of jeans, a pair of shoes, a skirt, and a top but has a limited budget in dollars. 
    Given different pricing options for each product, determine how many options our customer has to buy 1 of each 
    product. You cannot spend more money than the budgeted amount.

### Example
    priceOfJeans = [2, 3]
    priceOfShoes = [4]
    priceOfSkirts = [2, 3]
    priceOfTops = [1, 2]
    budgeted = 10

    The customer must buy shoes for 4 dollars since there is only one option. This leaves 6 dollars to spend on the 
    other 3 items. Combinations of prices paid for jeans, skirts, and tops respectively that add up to 6 dollars or 
    less are [2, 2, 2], [2, 2, 1], [3, 2, 1], [2, 3, 1]. There are 4 ways the customer can purchase all 4 items.

    Function Description

    Complete the getNumberOfOptions function in the editor below. The function must return an integer which 
    represents the number of options present to buy the four items.

    getNumberOfOptions has 5 parameters:
    int[] priceOfJeans: An integer array, which contains the prices of the pairs of jeans available.
    int[] priceOfShoes: An integer array, which contains the prices of the pairs of shoes available.
    int[] priceOfSkirts: An integer array, which contains the prices of the skirts available.
    int[] priceOfTops: An integer array, which contains the prices of the tops available.
    int dollars: the total number of dollars available to shop with.

    Constraints
    1 ≤ a, b, c, d ≤ 103
    1 ≤ dollars ≤ 109
    1 ≤ price of each item ≤ 109
    Note: a, b, c and d are the sizes of the four price arrays

### Solution

    def shoppingOptions(pairOfJeans, pairOfShoes, pairOfSkirts, pairOfTops, dollars):
        """
        :type pairOfJeans: List[int]
        :type pairOfShoes: List[int]
        :type pairOfSkirts: List[int]
        :type pairOfTops: List[int]
        :type dollars: int
        :rtype: int
        """
        
        hash_map = {}
        count = 0
        
        for a in pairOfJeans:
            for b in pairOfShoes:
                curr_sum = a+b
                if curr_sum in hash_map:
                    hash_map[curr_sum] += 1
                else:
                    hash_map[curr_sum] = 1
                
        for c in pairOfSkirts:
            for d in pairOfTops:
                curr_val = dollars - (c + d)
                li_keys = [k for k in hash_map if k <= curr_val]
                values = [hash_map.get(k) for k in li_keys]
                count += sum(values)
                
        return count

### My Solution

    def shoppingOptions(pairOfJeans, pairOfShoes, pairOfSkirts, pairOfTops, dollars):
        """
        :type pairOfJeans: List[int]
        :type pairOfShoes: List[int]
        :type pairOfSkirts: List[int]
        :type pairOfTops: List[int]
        :type dollars: int
        :rtype: int
        """
        
        hash_map = {}
        count = 0
        
        for a in pairOfJeans:
            for b in pairOfShoes:
                curr_sum = a+b
                if curr_sum in hash_map:
                    hash_map[curr_sum] += 1
                else:
                    hash_map[curr_sum] = 1
        print(hash_map)
        for c in pairOfSkirts:
            for d in pairOfTops:
                curr_val = dollars - (c + d)
                for key, value in hash_map.items():
                    if key <= curr_val:
                        count += value
                # li_keys = [k for k in hash_map if k <= curr_val]
                # values = [hash_map.get(k) for k in li_keys]
                # print(curr_val, li_keys, values)
                # count += sum(values)
                
        return count

***

## Q15

    You are assigned to put some amount of boxes onto one truck. You are given a 2D array boxTypes, where boxTypes[i] = [numberOfBoxesi, numberOfUnitsPerBoxi]:

    numberOfBoxesi is the number of boxes of type i.
    numberOfUnitsPerBoxi is the number of units in each box of the type i.
    You are also given an integer truckSize, which is the maximum number of boxes that can be put on the truck. You can choose any boxes to put on the truck as long as the number of boxes does not exceed truckSize.

    Return the maximum total number of units that can be put on the truck.

### Example 1:

    Input: boxTypes = [[1,3],[2,2],[3,1]], truckSize = 4
    Output: 8
    Explanation: There are:
    - 1 box of the first type that contains 3 units.
    - 2 boxes of the second type that contain 2 units each.
    - 3 boxes of the third type that contain 1 unit each.
    You can take all the boxes of the first and second types, and one box of the third type.
    The total number of units will be = (1 * 3) + (2 * 2) + (1 * 1) = 8.

### Example 2:

    Input: boxTypes = [[5,10],[2,5],[4,7],[3,9]], truckSize = 10
    Output: 91

### Solution
    class Solution:
        def maximumUnits(self, B: List[List[int]], T: int) -> int:
            B.sort(key=lambda x: x[1], reverse=True)
            ans = 0
            for b,n in B:
                boxes = min(b, T)
                ans += boxes * n
                T -= boxes
                if T == 0: return ans
            return ans

***

## Q16

    A newly designed keypad was tested, where a tester pressed a sequence of n keys, one at a time.

    You are given a string keysPressed of length n, where keysPressed[i] was the ith key pressed in the testing sequence, and a sorted list releaseTimes, where releaseTimes[i] was the time the ith key was released. Both arrays are 0-indexed. The 0th key was pressed at the time 0, and every subsequent key was pressed at the exact time the previous key was released.

    The tester wants to know the key of the keypress that had the longest duration. The ith keypress had a duration of releaseTimes[i] - releaseTimes[i - 1], and the 0th keypress had a duration of releaseTimes[0].

    Note that the same key could have been pressed multiple times during the test, and these multiple presses of the same key may not have had the same duration.

    Return the key of the keypress that had the longest duration. If there are multiple such keypresses, return the lexicographically largest key of the keypresses.

### Example 1:

    Input: releaseTimes = [9,29,49,50], keysPressed = "cbcd"
    Output: "c"
    Explanation: The keypresses were as follows:
    Keypress for 'c' had a duration of 9 (pressed at time 0 and released at time 9).
    Keypress for 'b' had a duration of 29 - 9 = 20 (pressed at time 9 right after the release of the previous character and released at time 29).
    Keypress for 'c' had a duration of 49 - 29 = 20 (pressed at time 29 right after the release of the previous character and released at time 49).
    Keypress for 'd' had a duration of 50 - 49 = 1 (pressed at time 49 right after the release of the previous character and released at time 50).
    The longest of these was the keypress for 'b' and the second keypress for 'c', both with duration 20.
    'c' is lexicographically larger than 'b', so the answer is 'c'.

### Example 2:

    Input: releaseTimes = [12,23,36,46,62], keysPressed = "spuda"
    Output: "a"
    Explanation: The keypresses were as follows:
    Keypress for 's' had a duration of 12.
    Keypress for 'p' had a duration of 23 - 12 = 11.
    Keypress for 'u' had a duration of 36 - 23 = 13.
    Keypress for 'd' had a duration of 46 - 36 = 10.
    Keypress for 'a' had a duration of 62 - 46 = 16.
    The longest of these was the keypress for 'a' with duration 16.

### Solution

    DESCRIPTION: This question asks for the key with largest duration releaseTimes[i] - releaseTimes[i - 1]. We can simple loop through each release time and calculate its difference to the previous time. If multiple characters have the same duration, we want to use the lexicographically largest.
    
    CODE:
    class Solution:
      def slowestKey(self, releaseTimes: List[int], keysPressed: str) -> str:
          slowest_key = 'a'
          longest_duration = 0
          n = len(keysPressed)

          for i in range(n):
              pressedTime = releaseTimes[i - 1] if i > 0 else 0
              duration = releaseTimes[i] - pressedTime
              if duration == longest_duration:
                  slowest_key = max(slowest_key, keysPressed[i])
              elif duration > longest_duration:
                  slowest_key = keysPressed[i]
                  longest_duration = duration

          return slowest_key

***

## Q17

    There is a school that has classes of students and each class will be having a final exam. You are given a 2D integer array classes, where classes[i] = [passi, totali]. You know beforehand that in the ith class, there are totali total students, but only passi number of students will pass the exam.

    You are also given an integer extraStudents. There are another extraStudents brilliant students that are guaranteed to pass the exam of any class they are assigned to. You want to assign each of the extraStudents students to a class in a way that maximizes the average pass ratio across all the classes.

    The pass ratio of a class is equal to the number of students of the class that will pass the exam divided by the total number of students of the class. The average pass ratio is the sum of pass ratios of all the classes divided by the number of the classes.

    Return the maximum possible average pass ratio after assigning the extraStudents students. Answers within 10-5 of the actual answer will be accepted.

### Example 1:

    Input: classes = [[1,2],[3,5],[2,2]], extraStudents = 2
    Output: 0.78333
    Explanation: You can assign the two extra students to the first class. The average pass ratio will be equal to (3/4 + 3/5 + 2/2) / 3 = 0.78333.

### Example 2:

    Input: classes = [[2,4],[3,9],[4,5],[2,10]], extraStudents = 4
    Output: 0.53485

### Solution

    double maxAverageRatio(vector<vector<int>>& classes, int extraStudents) {
        auto profit = [&](double pass, double total) {
            return (pass + 1) / (total + 1) - pass / total;
        };
        double total = 0;
        priority_queue<pair<double, array<int, 2>>> pq;
        for (auto &c : classes) {
            total += (double) c[0] / c[1];
            pq.push({profit(c[0], c[1]), {c[0], c[1]}});
        }
        while (extraStudents--) {
            auto [added_profit, c] = pq.top(); pq.pop();
            total += added_profit;
            pq.push({profit(c[0] + 1, c[1] + 1), {c[0] + 1, c[1] + 1}});
        }
        return total / classes.size();
    }

***

## Q18

    Given a string made up of integers 0 to 9, count the number of ways to split the string into prime numbers in the range of 2 to 1000 inclusive, using up all the characters in the string.

    Each prime number, pn, must not contain leading 0s, and 2 <= pn <= 1000.

    Constraints
    The input string does not contain any leading 0s.

### Example 1:

    Input: "31173"
    Output: 6

    Explanation:
    The string "31173" can be split into prime numbers in 6 ways:
    [3, 11, 7, 3]
    [3, 11, 73]
    [31, 17, 3]
    [31, 173]
    [311, 7, 3]
    [311, 73]

### Solution

    https://www.geeksforgeeks.org/count-of-ways-to-split-a-given-number-into-prime-segments/

    // C++ implementation to count total
    // number of ways to split a
    // string to get prime numbers

    #include <bits/stdc++.h>
    using namespace std;
    const int MOD = 1000000007;
    bool sieve[1000000];

    // Function to build sieve
    void buildSieve()
    {
        for (auto& i : sieve)
            i = true;

        sieve[0] = false;
        sieve[1] = false;

        for (int p = 2; p * p <= 1000000;
            p++) {

            // If p is a prime
            if (sieve[p] == true) {

                // Update all multiples
                // of p as non prime

                for (int i = p * p; i <= 1000000;
                    i += p)
                    sieve[i] = false;
            }
        }
    }

    // Function to check whether a number
    // is a prime number or not
    bool isPrime(string number)
    {
        int num = stoi(number);
        return sieve[num];
    }

    // Function to find the count
    // of ways to split string
    // into prime numbers
    int rec(string& number, int i,
            vector<int>& dp)
    {
        if (dp[i] != -1)
            return dp[i];

        int cnt = 0;

        for (int j = 1; j <= 6; j++) {

            // Number should not have a
            // leading zero and it
            // should be a prime number
            if (i - j >= 0
                && number[i - j] != '0'
                && isPrime(
                    number.substr(i - j, j))) {

                cnt += rec(
                    number, i - j, dp);
                cnt %= MOD;
            }
        }
        return dp[i] = cnt;
    }

    // Function to count the
    // number of prime strings
    int countPrimeStrings(string& number)
    {
        int n = number.length();
        vector<int> dp(n + 1, -1);
        dp[0] = 1;
        return rec(number, n, dp);
    }

    // Driver code
    int main()
    {
        buildSieve();

        string s1 = "3175";

        cout << countPrimeStrings(s1) << "\n";

        return 0;
    }

***

## Q19

    You are given a rectangular cake of size h x w and two arrays of integers horizontalCuts and verticalCuts where:
    horizontalCuts[i] is the distance from the top of the rectangular cake to the ith horizontal cut and similarly, and
    verticalCuts[j] is the distance from the left of the rectangular cake to the jth vertical cut.
    Return the maximum area of a piece of cake after you cut at each horizontal and vertical position provided in the arrays horizontalCuts and verticalCuts. Since the answer can be a large number, return this modulo 109 + 7.
    
### Example 1:

![image](https://user-images.githubusercontent.com/25654651/164943600-77bc1812-0378-42ee-8c5a-03c7f01cb903.png)

    Input: h = 5, w = 4, horizontalCuts = [1,2,4], verticalCuts = [1,3]
    Output: 4 
    Explanation: The figure above represents the given rectangular cake. Red lines are the horizontal and vertical cuts. After you cut the cake, the green piece of cake has the maximum area.

### Example 2:

![image](https://user-images.githubusercontent.com/25654651/164943605-031c342c-e6be-4398-8c67-fc1318a7bff3.png)

    Input: h = 5, w = 4, horizontalCuts = [3,1], verticalCuts = [1]
    Output: 6
    Explanation: The figure above represents the given rectangular cake. Red lines are the horizontal and vertical cuts. After you cut the cake, the green and yellow pieces of cake have the maximum area.

### Example 3:

    Input: h = 5, w = 4, horizontalCuts = [3], verticalCuts = [3]
    Output: 9

### Solution

    int maxArea(int h, int w, vector<int>& hCuts, vector<int>& vCuts) {
        sort(begin(hCuts), end(hCuts));
        sort(begin(vCuts), end(vCuts));
        auto max_h = max(hCuts[0], h - hCuts.back());
        auto max_v = max(vCuts[0], w - vCuts.back());
        for (auto i = 0; i < hCuts.size() - 1; ++i)
            max_h = max(max_h, hCuts[i + 1] - hCuts[i]);
        for (auto i = 0; i < vCuts.size() - 1; ++i)
            max_v = max(max_v, vCuts[i + 1] - vCuts[i]);        
        return (long)max_h * max_v % 1000000007;
    }

***

## Q20

![image](https://user-images.githubusercontent.com/25654651/164943635-47403a2f-ba76-49ac-8001-9acbf001e80b.png)

### Solution

    Similar approach - https://leetcode.com/problems/cheapest-flights-within-k-stops/
***

## Q21

    You want to schedule a list of jobs in d days. Jobs are dependent (i.e To work on the ith job, you have to finish all the jobs j where 0 <= j < i).

    You have to finish at least one task every day. The difficulty of a job schedule is the sum of difficulties of each day of the d days. The difficulty of a day is the maximum difficulty of a job done on that day.

    You are given an integer array jobDifficulty and an integer d. The difficulty of the ith job is jobDifficulty[i].

    Return the minimum difficulty of a job schedule. If you cannot find a schedule for the jobs return -1.

### Example 1:

![image](https://user-images.githubusercontent.com/25654651/164943670-08799293-d9dc-4f18-a881-b40da7f6c06f.png)

    Input: jobDifficulty = [6,5,4,3,2,1], d = 2
    Output: 7
    Explanation: First day you can finish the first 5 jobs, total difficulty = 6.
    Second day you can finish the last job, total difficulty = 1.
    The difficulty of the schedule = 6 + 1 = 7 

### Example 2:

    Input: jobDifficulty = [9,9,9], d = 4
    Output: -1
    Explanation: If you finish a job per day you will still have a free day. you cannot find a schedule for the given jobs.

### Example 3:

    Input: jobDifficulty = [1,1,1], d = 3
    Output: 3
    Explanation: The schedule is one job per day. total difficulty will be 3.

### Solution

    const minDifficulty = (A, D) => {
        let n = A.length, inf = Infinity, maxd;
        
        if (n < D) return -1;
        
        let dp = new Array(n + 1).fill(Infinity);
        dp[n] = 0;
        
        for (let d = 1; d <= D; d++) {
            for (let i = 0; i <= n - d; i++) {
                maxd = 0, dp[i] = inf;

                for (let j = i; j <= n - d; j++) {
                    maxd =  Math.max(maxd, A[j]);
                    dp[i] = Math.min(dp[i], maxd + dp[j + 1]);
                }
            }
        }
        
        return dp[0];
    }

***

## Q21

    Write a function that takes a list of numbers and a target number, and then returns the number of unique pairs that add up to the target number.
    [X, Y] and [Y, X] are considered the same pair, and not unique.

### Example 1:

    Input: [1, 1, 2, 45, 46, 46], target = 47
    Output: 2

    Explanation:
    1 + 46 = 47
    2 + 45 = 47

### Example 2:

    Input: [1, 1], target = 2
    Output: 1

    Explanation:
    1 + 1 = 2

### Example 3:

    Input: [1, 5, 1, 5], target = 6
    Output: 1
    Explanation:
    [1, 5] and [5, 1] are considered the same, therefore there is only one unique pair that adds up to 6.

***

## Q22

    This problem is a variant of closest pair sum. You'll be given two arrays
    arr1 = { {1, 2000}, {2, 3000}, {3, 4000} }
    arr2 = { { 1, 5000 }, {2, 3000} }
    the first element of every pair represents id and the second value represents the value.
    and a target x = 5000
    Find the pairs from both the arrays whose vaue add upto a sum which is less than given target and should be closest to the target.

    Output for the above example:
    { {1, 2} } // Note that the output should be in id's

***

## Q23

    Given an array of strings words and an integer k, return the k most frequent strings.
    Return the answer sorted by the frequency from highest to lowest. Sort the words with the same frequency by their lexicographical order.

### Example 1:

    Input: words = ["i","love","leetcode","i","love","coding"], k = 2
    Output: ["i","love"]
    Explanation: "i" and "love" are the two most frequent words.
    Note that "i" comes before "love" due to a lower alphabetical order.

### Example 2:

    Input: words = ["the","day","is","sunny","the","the","the","sunny","is","is"], k = 4
    Output: ["the","is","sunny","day"]
    Explanation: "the", "is", "sunny" and "day" are the four most frequent words, with the number of occurrence being 4, 3, 2 and 1 respectively.
 
### Solution

    from heapq import heappop, heappush
    import re
    from typing import Counter, List

    class Down:
        def __init__(self, value):
            self.value = value

        def __lt__(self, other):
            return self.value > other.value

    def top_mentioned(k: int, keywords: List[str], reviews: List[str]) -> List[str]:
        patt = re.compile(r'\b(:?{})\b'.format('|'.join(keywords)), flags=re.IGNORECASE)
        counts = Counter(
            word
            for review in reviews
            for word in set(match[0].lower() for match in patt.finditer(review))
        )
        queue = []
        for word, count in counts.items():
            heappush(queue, (count, Down(word)))
            if len(queue) > k:
                heappop(queue)
        res = []
        while len(queue) > 0:
            res.append(heappop(queue)[1].value)
        return res[::-1]

    if __name__ == '__main__':
        k = int(input())
        keywords = [input() for _ in range(int(input()))]
        reviews = [input() for _ in range(int(input()))]
        res = top_mentioned(k, keywords, reviews)
        print(' '.join(res))   

*** 

## Q24

    You are given an array of logs. Each log is a space-delimited string of words, where the first word is the identifier.

    There are two types of logs:

    Letter-logs: All words (except the identifier) consist of lowercase English letters.
    Digit-logs: All words (except the identifier) consist of digits.
    Reorder these logs so that:

    The letter-logs come before all digit-logs.
    The letter-logs are sorted lexicographically by their contents. If their contents are the same, then sort them lexicographically by their identifiers.
    The digit-logs maintain their relative ordering.
    Return the final order of the logs.

### Example 1:

    Input: logs = ["dig1 8 1 5 1","let1 art can","dig2 3 6","let2 own kit dig","let3 art zero"]
    Output: ["let1 art can","let3 art zero","let2 own kit dig","dig1 8 1 5 1","dig2 3 6"]
    Explanation:
    The letter-log contents are all different, so their ordering is "art can", "art zero", "own kit dig".
    The digit-logs have a relative order of "dig1 8 1 5 1", "dig2 3 6".

### Example 2:

    Input: logs = ["a1 9 2 3 1","g1 act car","zo4 4 7","ab1 off key dog","a8 act zoo"]
    Output: ["g1 act car","a8 act zoo","ab1 off key dog","a1 9 2 3 1","zo4 4 7"]

### Solution

    public String[] reorderLogFiles(String[] logs) {
            
            Comparator<String> myComp = new Comparator<String>() {
                @Override
                public int compare(String s1, String s2) {
                    int s1SpaceIndex = s1.indexOf(' ');
                    int s2SpaceIndex = s2.indexOf(' ');
                    char s1FirstCharacter = s1.charAt(s1SpaceIndex+1);
                    char s2FirstCharacter = s2.charAt(s2SpaceIndex+1);
                    
                    if (s1FirstCharacter <= '9') {
                        if (s2FirstCharacter <= '9') return 0;
                        else return 1;
                    }
                    if (s2FirstCharacter <= '9') return -1;
                    
                    int preCompute = s1.substring(s1SpaceIndex+1).compareTo(s2.substring(s2SpaceIndex+1));
                    if (preCompute == 0) return s1.substring(0,s1SpaceIndex).compareTo(s2.substring(0,s2SpaceIndex));
                    return preCompute;
                }
            };
            
            Arrays.sort(logs, myComp);
            return logs;
        }

***

## Q25

    You are given an undirected graph. You are given an integer n which is the number of nodes in the graph and an array edges, where each edges[i] = [ui, vi] indicates that there is an undirected edge between ui and vi.

    A connected trio is a set of three nodes where there is an edge between every pair of them.

    The degree of a connected trio is the number of edges where one endpoint is in the trio, and the other is not.

    Return the minimum degree of a connected trio in the graph, or -1 if the graph has no connected trios.

### Example 1:

![image](https://user-images.githubusercontent.com/25654651/164943921-121138ee-0f80-4345-a72c-ff2711075294.png)

    Input: n = 6, edges = [[1,2],[1,3],[3,2],[4,1],[5,2],[3,6]]
    Output: 3
    Explanation: There is exactly one trio, which is [1,2,3]. The edges that form its degree are bolded in the figure above.

### Example 2:

![image](https://user-images.githubusercontent.com/25654651/164943927-987c74b5-8601-4a6c-837f-5706ce174f61.png)

    Input: n = 7, edges = [[1,3],[4,1],[4,3],[2,5],[5,6],[6,7],[7,5],[2,6]]
    Output: 0
    Explanation: There are exactly three trios:
    1) [1,4,3] with degree 0.
    2) [2,5,6] with degree 2.
    3) [5,6,7] with degree 2.

### Solution

    int minTrioDegree(int n, vector<vector<int>>& edges) {
        vector<set<int>> al(n + 1);
        vector<int> cnt(n + 1);
        int res = INT_MAX;
        for (auto &e: edges) {
            al[min(e[0], e[1])].insert(max(e[0], e[1]));
            ++cnt[e[0]];
            ++cnt[e[1]];
        }
        for (auto t1 = 1; t1 <= n; ++t1)
            for (auto it2 = begin(al[t1]); it2 != end(al[t1]); ++it2)
                for (auto it3 = next(it2); it3 != end(al[t1]); ++it3)
                    if (al[*it2].count(*it3))
                        res = min(res, cnt[t1] + cnt[*it2] + cnt[*it3] - 6);
        return res == INT_MAX ? -1 : res;
    }

*** 

## Q26

    Given array, delete the maximum contiguous subarray of size k from the original array and return the sum

### Solution

    Approach: Find maximum contiguous subarray sum of size k, subract from the sum of original array

## Q27

    Given array, return the index of the least absolute difference of the averages from two parts of the array
    
### Example 1:

    5
    1 3 2 4 5
    Output:
    1

    Explanation:
    Index 1: [1], [3,2,4,5]
    Averages are 1 and 3 respectively (floor is mentioned in the question)
    abs(1 - 3) = 2
    Index 2: [1,3], [2,4,5]
    Averages are 2, 3
    abs(2 - 3) = 1
    Index 3: [1,3,2], [4,5]
    Averages are 2, 4
    abs(2 - 4) = 2
    Index 4: [1,3,2,4], [5]
    Averages are 2, 5
    abs(2 - 5) = 3

    Index 2 has least difference, so return 2