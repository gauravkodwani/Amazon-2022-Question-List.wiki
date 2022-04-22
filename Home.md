## Q1

    Given the stock prices of n months, the net price change for the i-th month is defined as the absolute difference between the average of stock prices for the first i months and for the remaining (n−i) months where 1≤i≤n.
    Note that these averages are rounded down to an integer.

    The average of a set of integers here is defined as the sum of integers divided by the number of integers, rounded down to the nearest integer.
    For example, the average of [1, 2, 3, 4] is the floor of (1 + 2 + 3 + 4) / 4 = 2.5 and the floor of 2.5 is 2.

    Given an array of stock prices, find the month at which the net price change is minimum.
    If there are several such months, return the earliest month.


## Solution

   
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


***

## Q2 Min cost to join ropes of given lengths (https://www.geeksforgeeks.org/connect-n-ropes-minimum-cost/)

## Solution

    1. Similar to BFS in a matrix.
    2. Coding approach and Time complexity discussion for (1)
    3. Coding approach and Time complexity discussion for (2)


***

## Q3
    Given an array of points where points[i] = [xi, yi] represents a point on the X-Y plane and an integer k, return the k closest points to the origin (0, 0).
    The distance between two points on the X-Y plane is the Euclidean distance (i.e., √(x1 - x2)2 + (y1 - y2)2).
    You may return the answer in any order. The answer is guaranteed to be unique (except for the order that it is in).

![image](https://user-images.githubusercontent.com/25654651/164752150-8f2d8823-b7f6-4a17-95a4-2f430c59189b.png)

## Example 1:
    Input: points = [[1,3],[-2,2]], k = 1
    Output: [[-2,2]]
    Explanation:
    The distance between (1, 3) and the origin is sqrt(10).
    The distance between (-2, 2) and the origin is sqrt(8).
    Since sqrt(8) < sqrt(10), (-2, 2) is closer to the origin.
    We only want the closest k = 1 points from the origin, so the answer is just [[-2,2]].

## Example 2:
    Input: points = [[3,3],[5,-1],[-2,4]], k = 2
    Output: [[3,3],[-2,4]]
    Explanation: The answer [[-2,4],[3,3]] would also be accepted.

## Solution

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


***

## Q4

    Amazon Alexa AI team is working to add feature that suggest days for camping based on the weather forecast. According to survey, a day is ideal for camping if the amount of rainfall has been non-increasing for the prior k days from the considered day and will be non-decreasing for the following k days from the considered day. Given the predicted rainfall for the next n days, find all ideal days. Formally a day is ideal if the following is true.
    day[i-k]>=day[i-k+1]>=....>=day[i-1]>=day[i]<=day[i+1]<=....<=day[i+k-1]<=day[i+k]
    Return the ideal days in ascending order. The ith element of the array represents the data for the day i+1. Example, given/Input day=[3,2,2,2,3,4], k=2
    here day1>=day2>=day3<=day4<=day5, so day3 is ideal
    also day2>=day3>=day4<=day5<=day6, so day4 is ideal
    The answer is [3,4]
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


## Solution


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

    Amazon warehouse has a group of n items of various wirghts lined up in a row. A segment of contiguously placed items can be shipped ogether if only if the difference betweeen the weihts of the heaviest and lightest item differs by at most k to avoid load imbalance.  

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

## Solution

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

  
## Q8

    John (1) and Jack (2), are friends who construct the wall as per the number of bricks given to them.
    They work turn by turn. John works in the increasing order starting from 1 with an increment of 1. Jack places twice the bricks as John places in previous turn. Goal is to find who placed the last brick and how many bricks will be placed in the end.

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
    Since total bricks to be placed were 13. But lastly sum became 18, hence lastly Jack has to place on 1 more brick. The correct answer in result array is:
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
    Since total bricks to be placed were 10. But lastly sum became 12, hence lastly John has to place on 1 more brick. The correct answer in result array is:
    result[0] = 1 // as John placed the last brick
    result[1] = 1 // only 1 brick was to be placed in the end"

## Solution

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

***

## Q11

    You are given a list of songs where the ith song has a duration of time[i] seconds.

    Return the number of pairs of songs for which their total duration in seconds is divisible by 60. Formally, we want the number of indices i, j such that i < j with (time[i] + time[j]) % 60 == 0.


## Example 1:

    Input: time = [30,20,150,100,40]
    Output: 3
    Explanation: Three pairs have a total duration divisible by 60:
    (time[0] = 30, time[2] = 150): total duration 180
    (time[1] = 20, time[3] = 100): total duration 120
    (time[1] = 20, time[4] = 40): total duration 60


## Example 2:

    Input: time = [60,60,60]
    Output: 3
    Explanation: All three pairs have a total duration of 120, which is divisible by 60.

## Solution

    int numPairsDivisibleBy60(vector<int>& time) {
        vector<int> c(60);
        int res = 0;
        for (int t : time) {
            res += c[(600 - t) % 60];
            c[t % 60] += 1;
        }
        return res;
    }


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

## Example 1:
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

## Solution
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
   

***

## Q13

    You are given nums, an array of positive integers of size 2 * n. You must perform n operations on this array.

    In the ith operation (1-indexed), you will:

    Choose two elements, x and y.
    Receive a score of i * gcd(x, y).
    Remove x and y from nums.
    Return the maximum score you can receive after performing n operations.

    The function gcd(x, y) is the greatest common divisor of x and y.

## Example 1:
    Input: nums = [1,2]
    Output: 1
    Explanation: The optimal choice of operations is:
    (1 * gcd(1, 2)) = 1

## Example 2:
    Input: nums = [3,4,6,8]
    Output: 11
    Explanation: The optimal choice of operations is:
    (1 * gcd(3, 6)) + (2 * gcd(4, 8)) = 3 + 8 = 11

## Example 3:
    Input: nums = [1,2,3,4,5,6]
    Output: 14
    Explanation: The optimal choice of operations is:
    (1 * gcd(1, 5)) + (2 * gcd(2, 4)) + (3 * gcd(3, 6)) = 1 + 4 + 9 = 14

## Solution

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