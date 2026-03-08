# test.py.
import random
import time

# Partition function
def partition(arr, low, high):
    pivot = arr[high]  # choose last element as pivot
    i = low - 1

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1


# Iterative QuickSort
def quicksort_iterative(arr):

    stack = []

    stack.append((0, len(arr) - 1))

    while stack:
        low, high = stack.pop()

        if low < high:
            pivot_index = partition(arr, low, high)

            stack.append((low, pivot_index - 1))
            stack.append((pivot_index + 1, high))


def main():

    SIZE = 10_000_000

    print("Generating dataset...")
    data = [random.randint(1, 10000000) for _ in range(SIZE)]

    print("Sorting dataset using Iterative QuickSort...")

    start = time.time()

    quicksort_iterative(data)

    end = time.time()

    print("Sorting completed.")
    print("Items sorted:", len(data))
    print("Time taken:", round(end - start, 2), "seconds")


if __name__ == "__main__":
    main()
