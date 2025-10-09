def longest_positive_streak(nums):
    max_streak = 0
    curr_streak = 0
    for n in nums:
        if n > 0:
            curr_streak += 1
            max_streak = max(max_streak, curr_streak)
        else:
            curr_streak = 0
    return max_streak
